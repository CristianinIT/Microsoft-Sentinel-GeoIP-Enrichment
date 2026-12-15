# Implementation Guide

## Microsoft Sentinel Automated GeoIP Incident Enrichment

### Overview

This document outlines the implementation of my Microsoft Sentinel GeoIP incident enrichment project, including the configuration of security telemetry collection, scheduled analytics rules, incident correlation, and Azure Logic Apps automation.

The solution was developed and successfully tested in a personal Microsoft Azure lab environment.

The primary objective was to automate the collection of geographic information associated with public IP addresses found in Microsoft Sentinel security incidents and document those findings directly within the associated incident.

For the complete architecture, refer to [Solution Architecture](architecture.md).

---

## Phase 1: Azure Environment Configuration

### 1.1 Azure Resources

I configured the following resources to support the project:

| Azure Resource | Purpose |
|---|---|
| Windows Virtual Machine | Generate authentication-related security events |
| Log Analytics Workspace | Collect and store security telemetry |
| Microsoft Sentinel | Analyze logs and manage security incidents |
| Azure Monitor Agent (AMA) | Collect Windows security events |
| Data Collection Rule (DCR) | Define security event collection settings |
| Azure Logic Apps | Execute automated incident enrichment |
| Managed Identity | Authenticate supported Azure resource connections |

The virtual machine served as the primary source of authentication telemetry.

### 1.2 Windows Authentication Events

I used Windows Event Viewer to verify the generation of authentication-related events.

The primary Event IDs investigated were:

- **4624:** Successful account logon
- **4625:** Failed account logon

Successful Remote Desktop authentication events were particularly useful because a Logon Type 10 event contained a public source IP address that could be used for GeoIP enrichment.

This provided a controlled way to generate authentication telemetry for testing the detection workflow.

---

## Phase 2: Security Event Collection

### 2.1 Azure Monitor Agent Configuration

I configured the Azure Monitor Agent on the Windows virtual machine to forward Windows security telemetry to Azure Monitor.

### 2.2 Data Collection Rule

I configured a Data Collection Rule to collect Windows Security events and forward them to the appropriate Log Analytics workspace.

During testing, I inspected the event collection configuration, including the following XPath filter:

`Security!*`

This filter selects Windows Security log events.

I also investigated the destination stream to ensure security events were being collected into the expected table.

### 2.3 Verify Security Event Ingestion

After configuring the collection pipeline, I used Kusto Query Language (KQL) to verify that authentication events were arriving in Microsoft Sentinel.

The `SecurityEvent` table was used to investigate:

- Event IDs
- Event generation timestamps
- Logon types
- Source IP addresses
- Event ingestion timestamps

I compared Windows Event Viewer records with Log Analytics results to confirm successful ingestion.

**Validation outcome:** Confirmed that Event IDs 4624 and 4625 were being collected successfully.

During troubleshooting, I observed that authentication events did not always appear immediately in Log Analytics. I accounted for ingestion latency before making additional configuration changes.

---

## Phase 3: Authentication Detection with KQL

### 3.1 Develop Authentication Detection Query

I developed a KQL query to identify authentication events containing source IP addresses.

The query uses the following fields from the `SecurityEvent` table:

| Field | Description |
|---|---|
| `TimeGenerated` | Timestamp of the security event |
| `EventID` | Windows authentication event identifier |
| `Computer` | Device associated with the event |
| `Account` | Account associated with the event |
| `IpAddress` | Source IP information |
| `SourceIP` | Extracted IP field used for entity mapping |

The `SourceIP` field is created from `IpAddress` using KQL.

I configured the query to exclude empty IP values and placeholder values such as `-`.

The complete query is available in [authentication-detection.kql](../kql/authentication-detection.kql).

### 3.2 Validate the Query

I executed the query directly in Microsoft Sentinel Logs before using it in an analytics rule.

During testing, I confirmed that a successful Remote Desktop authentication event contained a public IP address.

This provided the source data required for the enrichment workflow.

---

## Phase 4: Microsoft Sentinel Analytics Rule

### 4.1 Create a Scheduled Analytics Rule

I created a scheduled analytics rule named:

**LAB - GeoIP Enrichment Test**

The rule was designed to detect matching Windows authentication events and generate security alerts containing the source IP information.

During testing, I adjusted the rule's query lookback period to investigate both historical and newly generated security events.

The final testing process used a five-hour event query window, with the analytics rule's scheduling and lookup settings configured to evaluate recent activity.

### 4.2 Configure IP Entity Mapping

I configured entity mapping using the following values:

| Setting | Configuration |
|---|---|
| Entity Type | IP |
| Identifier | Address |
| Source Column | SourceIP |

This allowed Microsoft Sentinel to associate an IP entity with generated security alerts.

### 4.3 Validate Security Alert Creation

After updating the analytics rule, I generated new authentication activity and verified the resulting alerts.

I used the `SecurityAlert` table to inspect:

- Alert name
- Alert generation time
- SystemAlertId
- Entities
- EntityCount

The validation query is available in [alert-entity-validation.kql](../kql/alert-entity-validation.kql).

**Validation outcome:** Successfully generated a security alert containing one mapped IP entity. The `Entities` field contained the expected public source IP address.

---

## Phase 5: Azure Logic Apps Playbook Development

### 5.1 Create the Playbook

I developed a Logic Apps playbook named:

**Get-GeoIP-And-TagIncident**

The playbook was designed to retrieve IP addresses associated with a selected security incident, enrich those IPs with geographic information, and add the findings to the incident.

The workflow was tested manually from Microsoft Sentinel rather than through an automatic incident creation rule.

### 5.2 Configure the Microsoft Sentinel Trigger

I configured the Logic App using the **Microsoft Sentinel incident** trigger.

This trigger provides information about the incident selected for enrichment.

The incident's Sentinel identifier is used later to retrieve its associated security alerts.

### 5.3 Retrieve Incident IP Information

During initial development, I used the Microsoft Sentinel **Entities - Get IPs** action.

However, testing revealed that the incident trigger did not consistently expose the expected IP entities.

To improve the solution, I incorporated an Azure Monitor Logs query to retrieve IP evidence through the relationship between incidents and alerts.

The final enrichment workflow relies on the incident-specific KQL query rather than selecting the newest unrelated security alert.

---

## Phase 6: Incident-to-Alert Correlation

### 6.1 Identify the Correlation Issue

During testing, the initial Logic App query retrieved the most recent matching GeoIP alert using:

`top 1 by TimeGenerated desc`

Although this approach returned an IP address, it did not verify that the alert belonged to the incident being investigated.

This created a potential data integrity issue where geographic information from one alert could be associated with a different incident.

### 6.2 Investigate Incident and Alert Relationships

I investigated the following Microsoft Sentinel tables:

- `SecurityIncident`
- `SecurityAlert`

I identified the relationship between:

- `SecurityIncident.AlertIds`
- `SecurityAlert.SystemAlertId`

I used KQL to retrieve an incident's associated alert IDs and match them with the corresponding security alerts.

I also used the `arg_max()` function to select the latest recorded state of each incident.

### 6.3 Implement the Correlation Query

The improved query performs the following operations:

1. Identifies the target Sentinel incident number.
2. Retrieves the incident's associated alert IDs.
3. Joins those IDs with matching security alerts.
4. Parses the alert's `Entities` field.
5. Extracts entities of type IP.
6. Returns the associated `SourceIP` information.

The tested query is documented in [incident-correlation.kql](../kql/incident-correlation.kql).

### 6.4 Integrate Dynamic Incident Identification

After validating the correlation query in Log Analytics, I incorporated it into the **Azure Monitor Logs — Run query and list results** action.

I replaced the hardcoded incident number with the **Incident Sentinel ID** supplied dynamically by the Microsoft Sentinel trigger.

The final Logic App query returns unique source IP addresses associated with the selected incident.

**Validation outcome:** Successfully retrieved an IP address from an alert associated with the selected security incident.

This improvement ensured that the enrichment workflow used specific evidence instead of relying on the newest available alert.

---

## Phase 7: GeoIP REST API Integration

### 7.1 Configure the HTTP Request

I configured an HTTP action to query the ipwho.is GeoIP service.

The endpoint format was:

`https://ipwho.is/{SourceIP}`

The public source IP address is dynamically supplied using the results of the incident correlation query.

### 7.2 Process the Lookup Results

The workflow uses a **For each** control to process the IP addresses returned by the Azure Monitor Logs query.

Inside the loop, the HTTP action requests geographic information for the current IP.

### 7.3 Validate API Response

I implemented a Logic Apps condition to evaluate whether the lookup succeeded.

The condition evaluates the API response's `success` property against the Boolean value `true`.

This prevents unsuccessful GeoIP responses from proceeding through the normal enrichment comment action.

### 7.4 Document the Results

When the API returns a successful response, the workflow uses the Microsoft Sentinel **Add comment to incident (V3)** action.

The resulting comment includes information such as:

- Associated security incident
- Source IP address
- Geographic information returned by the API
- Enrichment source

**Validation outcome:** Successfully retrieved geographic context for a public IP address and added the information to the selected incident.

---

## Phase 8: Identity and Access Management

### 8.1 Configure Authentication

During implementation, I encountered authentication and authorization issues affecting connections between Azure Logic Apps, Log Analytics, and Microsoft Sentinel.

I investigated the permissions required for the workflow to query security telemetry and update incident records.

### 8.2 Managed Identity and Azure RBAC

I configured managed identity authentication for the Azure Monitor Logs connection and reviewed the required Azure role assignments.

Relevant permissions included:

- **Log Analytics Reader:** Read workspace telemetry.
- **Microsoft Sentinel Responder:** Support permitted incident operations.
- **Microsoft Sentinel Automation Contributor:** Permit the Sentinel service to execute applicable playbooks through the authorized resource group.

I also investigated tenant-related connector authentication errors and corrected the connection configuration.

Role assignments were applied to the appropriate identity and resource scope rather than assuming that one role would authorize every workflow operation.

### 8.3 Validate Access

I verified that the Logic App could execute Log Analytics queries and complete the required Sentinel incident actions.

**Validation outcome:** The workflow successfully accessed the necessary resources and completed its enrichment operation.

---

## Phase 9: End-to-End Testing and Validation

### 9.1 Generate Security Telemetry

I started the Windows virtual machine and generated new authentication events.

I used Windows Event Viewer and Log Analytics queries to verify collection of the resulting security activity.

### 9.2 Validate Alert Generation

I confirmed that the scheduled analytics rule generated a new security alert containing a public IP entity.

### 9.3 Validate Incident Correlation

I executed the incident correlation query and confirmed that it returned:

- IncidentNumber
- AlertName
- SourceIP
- LinkedAlertId

All four fields populated successfully.

### 9.4 Execute the Logic App

I manually ran the GeoIP enrichment playbook against the selected Microsoft Sentinel incident.

I reviewed the Logic App run history to inspect the completed workflow.

The Azure Monitor Logs query returned the incident-associated IP address, which was passed to the GeoIP HTTP request.

### 9.5 Verify the Incident Comment

I returned to the corresponding incident in Microsoft Defender and confirmed that the workflow successfully added a comment containing the IP address and geographic enrichment information.

**Final validation:** Successfully demonstrated the complete workflow from security telemetry collection through incident-specific GeoIP enrichment and automated incident documentation.

---

## Production Considerations

This project is a successfully tested lab proof of concept.

Before deploying the workflow into a production environment, additional improvements would be necessary:

- Validate private, reserved, and invalid IP addresses before external API requests.
- Implement retry and failure-handling logic.
- Handle delayed incident and alert ingestion.
- Prevent duplicate enrichment comments.
- Validate processing of incidents containing multiple IP addresses.
- Implement automated execution through Microsoft Sentinel automation rules.
- Evaluate API rate limits, availability, and data handling requirements.
- Apply appropriate monitoring and least-privilege permission reviews.

The successful lab test establishes the functionality of the primary workflow but does not replace comprehensive production validation.

---

## Implementation Outcome

Through this project, I successfully implemented and validated a Microsoft Sentinel security automation workflow that integrates Windows authentication monitoring, KQL-based detection, incident-to-alert correlation, external GeoIP enrichment, and incident documentation.

The most significant technical improvement involved replacing a query that retrieved the newest alert with a correlation-based approach that retrieves evidence belonging to the selected incident.

This project provided hands-on experience with SIEM engineering, SOAR workflows, Azure security monitoring, KQL, REST API integration, identity and access management, and incident response automation.
