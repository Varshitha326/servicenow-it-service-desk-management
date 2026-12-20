
# Flow Designer: New Incident Automation

## Flow Details
- Name: IT Service Desk - New Incident Automation
- Application: Global
- Table: Incident [incident]

## Trigger
- Trigger type: Record
- Trigger condition: Created
- Record table: Incident [incident]

## Action
- Action: Log
- Message: New Incident Created with its incident number.

## Expected Result
When a new incident is created, the flow
automatically executes the configured action.

## Testing
- Created a test incident.
- Checked the flow execution.
- Execution status: Completed.
