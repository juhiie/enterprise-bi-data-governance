# Enterprise Data Reconciliation | Spring 2021

## Business problem
Employee distribution lists and HR records could become inconsistent as personnel changed.

## Contribution
Collected HR records and Outlook distribution lists across multiple geographic locations, organized the extracts in Excel and used VLOOKUP to check whether directory email addresses appeared in the HR records.

## Workflow
```mermaid
flowchart LR
 A[Outlook list] --> C[Excel comparison]
 B[SAP SuccessFactors records] --> C
 C --> D[Exact email lookup]
 D --> E{Match found}
 E -->|Yes| F[Matched record]
 E -->|No| G[Exception for review]
```

## Interpretation
An unmatched record indicates a potential discrepancy, not proof that an employee has left. Exceptions require HR validation.

## Tools
Excel, VLOOKUP, Outlook, SAP SuccessFactors.

No employee records or actual discrepancy counts are included.
