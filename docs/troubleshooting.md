# Troubleshooting and Lessons Learned

## Microsoft Sentinel Automated GeoIP Incident Enrichment

### Overview

During the implementation of my Microsoft Sentinel GeoIP enrichment project, I encountered several technical challenges involving Windows security event ingestion, KQL queries, alert entity mapping, Azure permissions, and Azure Logic Apps automation.

This document outlines the issues I encountered, how I investigated them, the solutions I implemented, and the lessons I learned.

Rather than immediately changing configurations when something failed, I focused on isolating each problem, validating the underlying data, and testing the solution before continuing to the next stage of the project.

For additional project details, see the [Implementation Guide](implementation.md) and [Solution Architecture](architecture.md).

---

## Challenge 1: Windows Security Events Not Appearing in Microsoft Sentinel

### Problem

After setting up a virtual machine, Azure Monitor Agent (AMA), and Data Collection Rule (DCR), I noticed that Windows authentication events were visible in Event Viewer but were not immediately appearing in Microsoft Sentinel.

Specifically, I could see Event IDs 4624 and 4625 being generated on the virtual machine, but KQL queries against the `SecurityEvent` table initially returned no matching records.

### Investigation

I approached the issue by verifying each component of the log collection pipeline.

1. Confirmed that Windows Event Viewer contained the expected authentication events.
2. Verified that the Azure Monitor Agent was installed and collecting data.
3. Reviewed the Data Collection Rule, including the Windows Security event collection settings.
4. Queried the `SecurityEvent` table to determine whether other security events were being received.
5. Expanded the KQL query time range to investigate historical records.
6. Compared event generation timestamps with ingestion timestamps.

The following query helped determine whether authentication events were being collected:

```kql
SecurityEvent
| where TimeGenerated > ago(14d)
| summarize
    TotalEvents = count(),
    AuthenticationEvents = countif(EventID in (4624, 4625)),
    LastEvent = max(TimeGenerated),
    LastAuthenticationEvent = maxif(
        TimeGenerated,
        EventID in (4624, 4625)
    ),
    LastIngested = max(ingestion_time())
```

### Resolution

After reviewing the configuration and querying a larger time window, I confirmed that the authentication events were successfully reaching Log Analytics.

The apparent issue was related to ingestion latency and the time range used during investigation.

The DCR did not require modification.

### Verification

- Event IDs 4624 and 4625 appeared in the `SecurityEvent` table.
- Recent authentication events were visible after ingestion completed.
- Event timestamps and ingestion timestamps confirmed that data was being received.

### Lesson Learned

I learned the importance of distinguishing a data collection failure from an ingestion delay or a restrictive query.

Before modifying an agent or DCR, I should confirm whether data is arriving and evaluate the timestamps associated with the events.

---

## Challenge 2: KQL Queries Excluding Valid Authentication Events

### Problem

Although Windows authentication events were successfully being collected, some KQL queries returned no results or displayed empty source IP address fields.

This prevented my analytics rule from consistently identifying authentication events that could be used for GeoIP enrichment.

### Investigation

I simplified my original queries and investigated several potential causes:

- Query time windows that excluded older events.
- Filtering for Event IDs that were not present in the selected period.
- Authentication events with empty IP address fields.
- Different Windows logon types.
- Incorrect comparison operators.

I discovered that some Event ID 4624 records did not contain source IP addresses.

However, a successful Remote Desktop authentication event with `LogonType == 10` contained a public IP address in the `IpAddress` field.

I also reviewed an earlier query containing an inequality comparison against a specific public IP address:

```kql
| where IpAddress != "72.xxx.xxx.xxx"
```

This operator excluded the specified address rather than selecting it.

### Resolution

I refined the query to extract the IP address from `IpAddress` and exclude records containing missing or placeholder values.

```kql
SecurityEvent
| where TimeGenerated > ago(5h)
| where EventID in (4624, 4625)
| extend SourceIP = tostring(IpAddress)
| where isnotempty(SourceIP) and SourceIP != "-"
| project TimeGenerated, EventID, Computer, Account, SourceIP
| order by TimeGenerated desc
```

The corrected query successfully returned authentication records containing the public IP address.

### Verification

- Event ID 4624 returned successfully.
- The Remote Desktop logon event contained a source IP address.
- The `SourceIP` column populated with the expected public IP.
- The query could be used to support Sentinel analytics rule testing.

The final detection query is available in [authentication-detection.kql](../kql/authentication-detection.kql).

### Lesson Learned

I learned that not all authentication events contain the same information.

Understanding Windows logon types, inspecting actual field values, and simplifying queries are essential when troubleshooting security detections.

I also reinforced the importance of validating KQL comparison operators before implementing them in detection rules.

---

## Challenge 3: Missing IP Entities in Microsoft Sentinel Security Alerts

### Problem

During the initial development of the enrichment workflow, I discovered that some security alerts did not contain the expected IP address entities.

This was an issue because the Logic App needed structured IP information to perform the external GeoIP lookup.

### Investigation

I investigated the `SecurityAlert` table to determine whether IP entities were being associated with generated alerts.

I examined the following fields:

- `AlertName`
- `SystemAlertId`
- `Entities`

I also calculated the number of associated entities using `array_length()`.

```kql
SecurityAlert
| where TimeGenerated > ago(24h)
| where AlertName contains "GeoIP"
| extend EntityCount = array_length(parse_json(Entities))
| project TimeGenerated, AlertName, SystemAlertId, EntityCount, Entities
| order by TimeGenerated desc
```

The initial results did not consistently contain the expected IP entity.

I then reviewed the scheduled analytics rule and verified that its KQL query returned a populated `SourceIP` field.

### Resolution

I confirmed the entity mapping configuration in the scheduled analytics rule:

| Setting | Configuration |
|---|---|
| Entity Type | IP |
| Identifier | Address |
| Source Column | SourceIP |

After verifying the mapping and updating the analytics rule, I generated new authentication activity and inspected the resulting security alert.

### Verification

The newly generated alert successfully returned:

- A populated `SystemAlertId`.
- `EntityCount` equal to `1`.
- An `Entities` field containing the expected public IP address.

The verification query is available in [alert-entity-validation.kql](../kql/alert-entity-validation.kql).

### Lesson Learned

I learned that successfully generating a security alert does not automatically guarantee that it contains all the structured evidence required by downstream automation.

Entity mapping must be validated independently before relying on alert data in an automated investigation workflow.

---

## Challenge 4: Microsoft Sentinel Incident Trigger Not Returning IP Entities

### Problem

While developing my Logic Apps playbook, I initially attempted to retrieve IP addresses using the Microsoft Sentinel **Entities - Get IPs** action.

However, the action returned an empty array during testing.

As a result, the subsequent `For each` loop had no IP addresses to process, preventing the GeoIP lookup from executing as intended.

### Investigation

I inspected the Microsoft Sentinel incident trigger output and the inputs and outputs of the `Entities - Get IPs` action.

I observed that the trigger did not provide the expected IP entity collection for the incident being tested.

However, separate KQL investigations confirmed that the underlying security alert contained an IP entity.

This indicated that the required evidence existed in the security data, even though it was not available through the trigger output I was using.

### Resolution

I introduced the **Azure Monitor Logs — Run query and list results** action into the Logic App.

Instead of relying exclusively on entities provided by the incident trigger, the workflow queried Log Analytics to retrieve IP addresses from security alert records.

This initially restored the ability to perform GeoIP enrichment.

I later improved the query to correlate alerts with the specific incident that triggered the workflow.

### Verification

- The Azure Monitor Logs action successfully returned a `SourceIP` value.
- The `For each` loop processed the returned result.
- The GeoIP HTTP request executed successfully.
- The Logic App added enrichment information to the incident.

### Lesson Learned

I learned that data available in a security alert may not always be present in the expected format within an automation trigger.

Inspecting action inputs and outputs is essential when troubleshooting Logic Apps.

I also gained experience using Log Analytics queries as an alternative method of retrieving security evidence.

---

## Challenge 5: Azure Logic Apps Authentication and Authorization Errors

### Problem

During the integration of Azure Logic Apps with Log Analytics and Microsoft Sentinel, I encountered connection authentication and authorization issues.

One of the errors involved an invalid authentication token tenant.

The Azure Monitor Logs connector was initially unable to execute the required query successfully.

I also encountered a separate Microsoft Sentinel playbook permission issue that prevented the intended execution or integration until the required permissions were reviewed.

### Investigation

I investigated the authentication and authorization configuration by:

1. Reviewing the identity associated with the Azure Monitor Logs connector.
2. Investigating the tenant mismatch affecting the existing connection.
3. Examining the managed identity configuration for the Logic App.
4. Reviewing the Azure RBAC roles required for Log Analytics and Microsoft Sentinel operations.
5. Checking whether the correct identities had access at the appropriate resource scopes.

Relevant roles and permissions included:

| Azure Role | Purpose |
|---|---|
| Log Analytics Reader | Read data from the Log Analytics workspace |
| Microsoft Sentinel Responder | Perform authorized incident operations |
| Microsoft Sentinel Automation Contributor | Allow the Microsoft Sentinel service to execute permitted playbooks |

These roles serve different purposes and may be assigned to different identities.

### Resolution

I configured managed identity authentication for the Azure Monitor Logs connection and corrected the authentication configuration.

I reviewed and configured the applicable Azure role assignments so the workflow and Microsoft Sentinel service had the permissions required for their respective operations.

### Verification

After correcting the authentication and permission issues:

- The Azure Monitor Logs action executed successfully.
- The Logic App retrieved security telemetry.
- The playbook could be executed against the selected incident.
- The incident comment action completed successfully.

### Lesson Learned

I gained a better understanding of the relationship between managed identities, API connections, Azure RBAC, and Microsoft Sentinel playbook execution permissions.

I also learned that authentication failures and authorization failures must be investigated separately.

Having administrative access to one Azure resource does not necessarily provide every identity involved in an automated workflow with the required permissions.

---

## Challenge 6: GeoIP Lookup Succeeded, but the Incident Comment Was Missing the IP Address

### Problem

After successfully executing the GeoIP lookup, I noticed that the incident comment did not initially display the source IP address.

The workflow executed, and the geographic information was available, but the comment was missing an important piece of investigation context.

### Investigation

I reviewed the Logic App run history and inspected the data passed between the following actions:

- Run query and list results
- For each
- GeoIP Lookup
- Condition
- Add comment to incident (V3)

I discovered that the comment expression referenced an incorrect property name.

The original expression used:

```text
item()?['Address']
```

However, the Log Analytics query returned the IP address under the property name `SourceIP`.

### Resolution

I updated the comment expression to reference the correct field:

```text
item()?['SourceIP']
```

I also verified that the GeoIP lookup condition checked whether the API response indicated success:

```text
body('GeoIP_Lookup')?['success']
```

The condition compared the returned value against the Boolean value `true`.

### Verification

After updating the expression:

- The Logic App completed successfully.
- The incident comment included the source IP address.
- The GeoIP information appeared alongside the IP address.
- The comment was generated in the selected incident.

### Lesson Learned

I learned the importance of inspecting the actual output structure of each Logic Apps action.

A workflow can complete successfully while still producing incomplete information if its dynamic content references the wrong property.

Successful execution and accurate output are separate validation requirements.

---

## Challenge 7: Incorrect Incident to Alert Association

### Problem

One of the most significant issues identified during this project involved the relationship between security incidents and security alerts.

The initial enrichment query selected the most recent matching GeoIP security alert using:

```kql
| top 1 by TimeGenerated desc
```

Although this successfully returned an IP address, it did not verify whether that alert belonged to the incident that triggered the Logic App.

This introduced a risk of associating an unrelated IP address with the selected security incident.

### Investigation

I investigated the relationship between the `SecurityIncident` and `SecurityAlert` tables.

I identified the following fields:

| Table | Field | Purpose |
|---|---|---|
| SecurityIncident | IncidentNumber | Identifies the Sentinel incident |
| SecurityIncident | AlertIds | Contains associated alert identifiers |
| SecurityAlert | SystemAlertId | Identifies a security alert |
| SecurityAlert | Entities | Contains structured security entities |

I developed a KQL query to match the alert identifiers stored in `SecurityIncident.AlertIds` with `SecurityAlert.SystemAlertId`.

The query also used `arg_max()` to retrieve the latest recorded state of the incident.

After confirming the incident to alert relationship, I parsed the alert's `Entities` field to retrieve its IP addresses.

### Resolution

I replaced the original newest alert query with incident specific correlation.

The improved query:

1. Identifies the target Sentinel incident.
2. Retrieves the alert IDs associated with that incident.
3. Joins those IDs with matching security alert records.
4. Extracts the associated IP entities.
5. Returns the source IP addresses for enrichment.

I first tested the query in Microsoft Sentinel Logs using a specific incident number.

After confirming the expected results, I updated the Logic App to use the dynamic **Incident Sentinel ID** from the Microsoft Sentinel incident trigger.

This eliminated the dependency on selecting the newest matching alert.

The validated query is available in [incident-correlation.kql](../kql/incident-correlation.kql).

### Verification

The incident correlation query successfully populated:

- `IncidentNumber`
- `AlertName`
- `SourceIP`
- `LinkedAlertId`

I then ran the updated Logic App against the selected incident.

The workflow retrieved the incident associated IP address, completed the GeoIP lookup, and generated the enrichment comment in the corresponding incident.

### Lesson Learned

This challenge reinforced the importance of data integrity in security automation.

A workflow can execute successfully while still retrieving incorrect or unrelated information.

I learned that reliable security enrichment requires validating the relationship between an incident and its associated evidence, rather than assuming that the newest alert is relevant.

This was one of the most valuable improvements made throughout the project because it addressed the accuracy of the investigation itself.

---

## Troubleshooting Methodology

Throughout the project, I followed a general troubleshooting approach:

1. **Identify the symptom:** Determine which component or action is not behaving as expected.
2. **Inspect the data:** Review Windows Event Viewer, Log Analytics results, or Logic App run history.
3. **Isolate the issue:** Simplify KQL queries or inspect individual workflow actions.
4. **Verify configuration:** Review collection rules, entity mappings, authentication, and permissions.
5. **Implement a targeted correction:** Modify only the component responsible for the issue.
6. **Validate the outcome:** Confirm the expected results after the change.
7. **Document the findings:** Record the problem, resolution, and lessons learned for future reference.

## Overall Lessons Learned

Building this project strengthened my understanding of several important cybersecurity concepts.

**Security telemetry:** I gained practical experience investigating the differences between event generation, collection, and ingestion.

**KQL investigations:** I developed stronger skills in filtering, parsing, joining, and validating security records.

**Security automation:** I learned how Logic Apps actions exchange information and how to troubleshoot missing or incorrectly referenced dynamic content.

**Identity and access management:** I gained experience investigating Azure connection authentication, managed identities, and role based permissions.

**Incident response:** I learned that enrichment accuracy depends on correctly associating security evidence with the corresponding incident.

**Testing and validation:** I reinforced the importance of validating both successful workflow execution and the accuracy of the generated output.

## Remaining Improvements

Although the end to end workflow was successfully tested in my Azure lab, additional improvements are needed before production deployment.

These include:

- Testing multiple incidents with different public IP addresses.
- Handling incidents that contain no IP entities.
- Filtering private, reserved, and invalid addresses before external API requests.
- Implementing retry and failure handling mechanisms.
- Accounting for delayed Log Analytics records.
- Preventing duplicate enrichment comments.
- Evaluating external API availability, request limits, and data privacy.
- Integrating the playbook with an automated Microsoft Sentinel incident rule.

These improvements are planned enhancements rather than functionality that has already been fully validated.

---

## Conclusion

This project provided hands on experience troubleshooting an end to end security monitoring and incident enrichment workflow.

The most important takeaway was that building functional automation is only part of the process. Ensuring the accuracy, reliability, and security of the information being processed is equally important.

By investigating problems across Windows authentication logging, Azure Monitor, Microsoft Sentinel, KQL, Azure RBAC, and Logic Apps, I gained experience troubleshooting interconnected cloud security services and validating the results of an automated investigation workflow.

The completed lab demonstrates a working proof of concept for incident specific GeoIP enrichment and establishes a foundation for further security automation development.
