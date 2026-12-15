
# Solution Architecture

## Overview

This project implements an incident enrichment workflow using Microsoft Sentinel, Azure Monitor, and Azure Logic Apps.

Windows authentication events are ingested into a Log Analytics workspace and analyzed by Microsoft Sentinel. When the scheduled analytics rule detects matching activity, it generates a security alert containing a mapped IP entity.

The alert is associated with a security incident that can be investigated and enriched using an Azure Logic Apps playbook.

## Architecture Diagram

```mermaid
flowchart TD
    A["Azure Windows Virtual Machine<br/>Security Events 4624 and 4625"]
    B["Azure Monitor Agent<br/>Data Collection Rule"]
    C["Log Analytics Workspace<br/>SecurityEvent"]
    D["Microsoft Sentinel<br/>Scheduled Analytics Rule"]
    E["Security Alert<br/>IP Entity Mapping"]
    F["Microsoft Sentinel Incident"]
    G["Azure Logic Apps<br/>GeoIP Enrichment Playbook"]
    H["KQL Incident-to-Alert Correlation<br/>SecurityIncident + SecurityAlert"]
    I["Extract SourceIP"]
    J["ipwho.is REST API"]
    K{"GeoIP Lookup Successful?"}
    L["Add Geographic Enrichment<br/>Comment to Incident"]
    M["Record Lookup Failure<br/>or Skip Comment"]

    A --> B --> C --> D --> E --> F
    F -->|"Playbook manually invoked"| G
    G --> H
    C -.->|"Incident and alert records"| H
    H --> I --> J --> K
    K -->|Yes| L
    K -->|No| M
    L --> F
```

## Architecture Components

### Azure Windows Virtual Machine

The Windows virtual machine serves as the source of authentication telemetry.

Security Event IDs include:

- 4624: Successful account logon
- 4625: Failed account logon

A successful Remote Desktop authentication event containing a public source IP was used to validate the GeoIP detection workflow.

### Azure Monitor Agent and Data Collection Rule

The Azure Monitor Agent collects Windows authentication events according to the configured Data Collection Rule.

Collected security telemetry is forwarded to the designated Log Analytics workspace.

### Log Analytics Workspace

The workspace stores security telemetry and makes it available for investigation through Kusto Query Language.

The project primarily uses:

- SecurityEvent
- SecurityAlert
- SecurityIncident

### Microsoft Sentinel

A scheduled analytics rule evaluates authentication events, extracts the source IP, and generates security alerts.

Entity mapping associates the SourceIP field with an IP address entity.

### Azure Logic Apps

A Logic Apps playbook enriches the selected security incident.

The workflow:

1. Receives the incident from the Microsoft Sentinel trigger.
2. Retrieves the incident's Sentinel identifier.
3. Executes a KQL query to find alerts belonging to the incident.
4. Extracts associated IP address entities.
5. Performs an HTTP request to the ipwho.is API.
6. Evaluates the API response.
7. Adds geographic enrichment information to the corresponding incident when the lookup succeeds.

### Incident-to-Alert Correlation

The KQL query correlates:

- SecurityIncident.AlertIds
- SecurityAlert.SystemAlertId

It then extracts the relevant IP entity from SecurityAlert.Entities.

This design prevents the playbook from relying on the newest unrelated security alert.

### Identity and Access Management

Azure managed identity authentication and role-based access controls authorize the playbook's Log Analytics and Microsoft Sentinel operations.

## Validated Outcome

The workflow was successfully tested by manually running the playbook against a Microsoft Sentinel incident.

The playbook retrieved the incident-associated IP address, performed the external GeoIP lookup, and added the enrichment results as a comment to the selected incident.

## Production Considerations

The implementation is a successfully tested lab proof of concept.

Additional testing and enhancements would be required before production deployment, including:

- Automatic execution through a Sentinel automation rule
- Retry handling for delayed telemetry and API failures
- Validation of private, reserved, and invalid IP addresses
- Duplicate enrichment prevention
- Testing incidents containing multiple IP addresses
- Monitoring API availability and request limits
