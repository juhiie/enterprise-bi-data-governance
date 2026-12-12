# Application Portfolio Management | Fall 2020

## Business problem
Application information was fragmented and incomplete. Managers needed centralized portfolio visibility and expenditure reporting.

## Contribution
Collected information from application owners, maintained a SharePoint list, configured a Domo SharePoint connector with hourly replacement refresh, imported financial Excel data and developed two dashboards with twelve analytical cards.

## Data flow
```mermaid
flowchart TD
 A[Application owners] --> B[Excel collection]
 B --> C[SharePoint list]
 C --> D[Hourly Domo refresh]
 E[Financial Excel workbook] --> F[Preview and replace dataset]
 D --> G[Portfolio dashboard]
 F --> H[Expenditure dashboard]
 G --> I[Management review]
 H --> I
```

## Business questions
| Question | Approach |
| --- | --- |
| Where are ownership and backup gaps? | Calculated fields and exception table |
| How are applications distributed? | Counts by team, architecture and portfolio |
| Where is expenditure concentrated? | Ranked application and department spending |
| How does expenditure vary over time? | Monthly filters and spend categories |

## Deliverables and value
Centralized reporting, repeatable portfolio refresh, visibility into missing information and financial decision support. Actual retirement decisions and realized savings are not quantified.

## Tools
Domo, SharePoint Online, Excel, Microsoft Teams.

This is a sanitized professional case study, not a runnable reproduction.
