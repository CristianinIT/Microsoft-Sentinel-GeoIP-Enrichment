# Microsoft Sentinel: Automated GeoIP Incident Enrichment

**Technologies:** Microsoft Sentinel | Azure Logic Apps | Azure Monitor | Log Analytics | KQL | REST API | Microsoft Entra ID

**Project Type:** Cybersecurity | SIEM | SOAR | Security Automation | Cloud Security

**Status:** Successfully implemented and tested in an Azure lab environment.

## Project Overview

Designed, implemented, and tested an automated security incident enrichment solution using Microsoft Sentinel and Azure Logic Apps.

The project demonstrates how Windows authentication events can be collected, analyzed, correlated with security incidents, and enriched with geographic information using an external IP intelligence API.

The solution reduces the manual effort involved in gathering geographic context for IP addresses and documenting investigation findings.

## Project Objectives

- Collect Windows authentication events from an Azure virtual machine.
- Ingest security logs into Microsoft Sentinel using Azure Monitor Agent.
- Develop KQL queries to identify relevant authentication activity.
- Configure scheduled analytics rules to generate security alerts.
- Associate source IP addresses with security alerts using entity mapping.
- Develop a Logic Apps playbook to automatically enrich incident information when invoked.
- Correlate security alerts with their associated incidents.
- Retrieve geographic information from an external GeoIP API.
- Automatically document the enrichment results within the corresponding security incident.

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Sentinel | SIEM platform for security monitoring, detection, and incident management |
| Azure Virtual Machines | Windows environment used to generate authentication events |
| Azure Monitor Agent | Collection and forwarding of Windows security events |
| Data Collection Rules | Configuration of security event collection |
| Log Analytics | Storage and analysis of security telemetry |
| Kusto Query Language | Security event filtering and incident correlation |
| Azure Logic Apps | Automated security investigation workflow |
| Microsoft Entra ID / Azure RBAC | Identity and permission management |
| ipwho.is REST API | Geographic enrichment of public IP addresses |

## Solution Architecture

The security automation workflow follows this process:

**Windows Virtual Machine → Azure Monitor Agent → Log Analytics → Microsoft Sentinel → Security Alert → Security Incident → Azure Logic Apps → GeoIP API → Incident Comment**

### 1. Security Event Collection

Configured an Azure Windows virtual machine to generate authentication events.

Collected Windows Security Event IDs:

- **4624:** Successful account logon.
- **4625:** Failed account logon.

Implemented Azure Monitor Agent and Data Collection Rules to forward these events to a Log Analytics workspace.

Verified successful ingestion through KQL queries against the `SecurityEvent` table.

### 2. Security Detection with Microsoft Sentinel

Developed a scheduled analytics rule to identify Windows authentication events containing source IP addresses.

Extracted IP information from the `IpAddress` field and exposed it as `SourceIP`.

Configured Microsoft Sentinel entity mapping using:

- Entity type: IP
- Identifier: Address
- Source field: SourceIP

Successfully validated that newly generated security alerts contained mapped IP entities.

### 3. Incident-to-Alert Correlation

Developed KQL queries to correlate security incidents with their associated alerts.

Used the following tables and fields:

- `SecurityIncident.AlertIds`
- `SecurityAlert.SystemAlertId`
- `SecurityAlert.Entities`

Implemented a join operation to retrieve alerts belonging to a specific incident.

This resolved an earlier design issue in which the workflow retrieved the most recent security alert without verifying that it belonged to the incident being investigated.

The improved approach ensures that the enrichment process retrieves IP evidence associated with the selected incident.

### 4. Automated GeoIP Enrichment

Developed an Azure Logic Apps playbook integrated with Microsoft Sentinel.

The workflow performs the following operations:

1. Receives the selected Microsoft Sentinel incident.
2. Retrieves the incident identifier from the trigger.
3. Executes a KQL query to identify associated security alerts.
4. Extracts IP address entities from those alerts.
5. Submits IP addresses to the ipwho.is REST API.
6. Evaluates whether the API request succeeded.
7. Retrieves available geographic information.
8. Adds an enrichment comment to the associated security incident.

### 5. Identity and Access Management

Configured appropriate Azure permissions to support the workflow.

Worked with managed identities and role-based access controls to authorize Log Analytics queries and Microsoft Sentinel operations.

Troubleshot authentication and authorization issues affecting Logic Apps connections and Azure resources.

## Technical Challenges and Troubleshooting

Throughout the implementation, several technical challenges were identified and resolved.

**Security log ingestion delays**

Investigated delays between Windows Event Viewer and Microsoft Sentinel. Validated Azure Monitor Agent connectivity, Data Collection Rules, and Log Analytics ingestion.

**KQL query filtering**

Troubleshot queries that excluded valid authentication records because of IP address filtering, logon types, and time-window conditions.

**Security alert entity mapping**

Resolved missing IP entity information by validating the analytics rule's `SourceIP` output and entity mapping configuration.

**Logic Apps authentication**

Troubleshot connector authentication and Azure permission issues to establish successful access to security telemetry.

**Incorrect incident association**

Identified a potential issue where enrichment could use the most recent unrelated security alert. Replaced this approach with incident-specific correlation using KQL joins.

**API integration and workflow conditions**

Validated external GeoIP API responses and configured conditional processing to ensure successful lookup results were documented.

## Testing and Validation

Successfully verified the following:

- Windows authentication events were generated and collected.
- Event IDs 4624 and 4625 were ingested into Microsoft Sentinel.
- A Remote Desktop logon event contained a public source IP.
- Scheduled analytics rules generated new security alerts.
- A generated alert contained a mapped IP entity.
- KQL successfully correlated an incident with its associated security alert.
- Azure Logic Apps successfully retrieved the incident-specific IP address.
- The external GeoIP API returned geographic information.
- The playbook successfully generated a comment in the corresponding Microsoft Sentinel incident.

**Final result:** Successfully completed a test run that enriched a selected security incident with geographic IP information and documented the results automatically.

## Security Considerations

The solution was implemented in an Azure home lab environment.

Geographic IP information provides investigative context but does not independently establish malicious activity or a user's precise physical location.

Additional improvements include:

- Filtering private, invalid, and reserved IP addresses.
- Implementing retry mechanisms and error handling.
- Preventing duplicate enrichment comments.
- Evaluating automated playbook execution through Sentinel automation rules.
- Reviewing external API availability, rate limits, and security requirements.

## Key Takeaways

This project strengthened my practical experience in:

- Security Information and Event Management (SIEM)
- Security Orchestration, Automation, and Response (SOAR)
- Microsoft Sentinel administration
- KQL threat investigation and log analysis
- Azure security monitoring
- Incident response automation
- REST API integrations
- Azure identity and access management
- Security troubleshooting and workflow validation

The most important lesson was understanding that successful automation requires more than executing a workflow. It also requires validating the accuracy of the data being processed and ensuring investigation findings are associated with the correct security incident.

## Project Screenshots

The following screenshots demonstrate the successful implementation and validation of the Microsoft Sentinel GeoIP enrichment workflow.

### 1. Security Event Collection

Windows authentication telemetry successfully ingested into Microsoft Sentinel.

![Windows Security Event Collection](screenshots/01-security-event-ingestion.png)

### 2. Sentinel IP Entity Mapping

Configured the analytics rule to map the SourceIP field as an IP address entity.

![Microsoft Sentinel IP Entity Mapping](screenshots/02-entity-mapping.png)

### 3. Alert Entity Validation

Verified that the generated security alert contained one mapped IP entity.

![Security Alert Entity Validation](screenshots/03-alert-validation.png)

### 4. Incident-to-Alert Correlation

Implemented KQL correlation between SecurityIncident and SecurityAlert to retrieve evidence belonging to the selected incident.

![Incident-to-Alert Correlation](screenshots/04-incident-correlation.png)

### 5. Azure Logic Apps Workflow

Configured the incident enrichment workflow using Microsoft Sentinel, Log Analytics queries, an external GeoIP lookup, and conditional incident commenting.

![Azure Logic Apps Workflow](screenshots/05-logic-app-workflow.png)

### 6. Successful Logic App Execution

Validated that the incident specific GeoIP enrichment workflow executed successfully.

![Successful Logic App Execution](screenshots/07-logic-app-run-results.png)

### 7. Enriched Security Incident

Confirmed that the Logic App added the geographic information and associated IP address to the correct security incident.

![Final GeoIP Incident Comment](screenshots/08-incident-comment.png)

## Project Documentation

- [Solution Architecture](docs/architecture.md)
- [Implementation Guide](docs/implementation.md)
- [Troubleshooting and Lessons Learned](docs/troubleshooting.md)
- [KQL Queries](kql/)
- [Project Screenshots](screenshots/)

## Project Outcome

Successfully designed and implemented a Microsoft Azure security automation proof of concept that demonstrates how security telemetry, incident correlation, external intelligence, and automated workflows can work together to support more efficient security investigations.

The project demonstrates hands-on knowledge applicable to SOC operations and cybersecurity analysis.
