
# UI Policy: Make Resolution Notes Mandatory

## Configuration
- Table: Incident [incident]
- Active: Yes
- On load: Yes
- Reverse if false: Yes
- Condition: State is Resolved

## UI Policy Action
- Field: Resolution notes (close_notes)
- Mandatory: True
- Visible: Leave alone
- Read only: Leave alone

## Expected Result
When an incident is in the Resolved state,
Resolution notes should become mandatory.

## Purpose
Ensures that support agents provide resolution
details before resolving an incident.
