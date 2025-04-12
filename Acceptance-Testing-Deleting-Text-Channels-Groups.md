## User Story - Deleting Text Channels

As an administrator, I want to permanently delete existing text channels (Groups) so that I can remove obsolete or unwanted channels from the platform. This requires selecting the target channel and confirming the action, as deletion is irreversible. Once deleted, the channel and its content should no longer be accessible.

Risk: High (Action is destructive and can lead to irreversible loss of messaging history if done incorrectly or accidentally).

Priority: High (Core Feature).


***


## Acceptance Criteria:

* Admin user can locate and select a specific text channel (Group) for deletion.
* Admin user initiates the delete action (e.g., clicks a 'Delete Channel' button).
* The deleted channel no longer appears in any channel lists and is inaccessible to all users.
* Users without administrative privileges do not have the option or capability to delete channels.

Test Results: **Success**