Basic design is as follows:

# Linkage
The basic behaviors once a freshdesk ticket (ticket) and github issue (issue) are linked are:
* when the issue is closed, add a note to the freshdesk ticket and update its status from waiting on development to open
* when new notes are added to the ticket, they are created as comments on the issue
* when a new comment that contains the text "@note" is added to the issue, that comment is copied to the ticket as a new note

## freshdesk webhook
An express endpoint will be created to handle events triggered from freshdesk. The API will accept a ticket number and an action string.

### "createIssue" action
* connects to freshdesk API to get ticket details
* connects to github API to create a new issue
* The content of the issue is copied from the ticket data
* A new comment is added to the issue with the URL to the ticket
* The ticketis updated to reference issue # (custom field on ticket)
* A new note is added to the ticket with the URL to the issue.

This will be triggered via an observer rule in freshdesk to look for status changes to "Waiting on Development" as a trigger and the custom field of "githubissue" is blank.