Basic design is as follows:

# Linkage
The basic behaviors once a freshdesk ticket (ticket) and github issue (issue) are linked are:
* when the issue is closed, add a note to the freshdesk ticket and update its status from waiting on development to open and clears the custom ticket field "githubissue"
* when new notes are added to the ticket, they are created as comments on the issue
* when a new comment that contains the text "@developer" is added to the issue, that comment is copied to the ticket as a new note

## freshdesk webhook
An express endpoint will be created to handle events triggered from freshdesk. The API will accept a ticket number and an action string.

### "createIssue" action
* connects to freshdesk API to get ticket details
* connects to github API to create a new issue
* The content of the issue is copied from the ticket data
* "linked" label added to issue
* A new comment is added to the issue with the URL to the ticket
* The ticket is updated to reference issue # (custom field on ticket)
* A new note is added to the ticket with the URL to the issue.

This will be triggered via an observer rule in freshdesk to look for status changes to "Waiting on Development" as a trigger and the custom field of "githubissue" is blank.

### "linkIssue" action
* connects to freshdesk API to get ticket details
* connects to github API to lookup issue
* A new comment is added to the issue with the URL to the ticket
* "linked" label added to issue
* A new note is added to the ticket with the URL to the issue.

This will be triggered via an observer rule in freshdesk to look for population of "githubissue" custom field and the status changes to "Waiting on Development". (Note difference here is the manual population of githubissue).

### "resolveIssue" action
* connects to freshdesk API to get ticket details
* connects to github API to lookup issue
* a new comment is added to the issue that the ticket was closed.
* issue has "linked" label removed

### "createComment" action
* connects to freshdesk API to get ticket details
* connects to github API to lookup issue
* newly added note is added as new comment to the issue, prefixed with "@freshdesk"

## github webhook
An express endpoints will be created to listen for issue and issue_comment events.

### "issue" hook
"labeled", "unlabeled", "closed" events will be triggered.

#### "labeled" event
If the incoming label is "linked" and a comment exists on the issue with the URL of a ticket, then:
* connect to freshdesk API and set "githubissue" field of ticket
* add note to ticket with link to issue
* update ticket status to "Waiting on Development"

#### "unlabeled" event
If the outgoing label is "linked" and a comment exists on the issue with the URL of a ticket, then:
* connect to freshdesk API and clear "githubissue" field of ticket
* update ticket status to "Open"

#### "closed" event
If the ticket contains label "linked" and a comment exists on the issue with the URL of a ticket, then:
* clear label "linked" from issue
* connect to freshdesk API and clear "githubissue" field of ticket
* update ticket status to "Open"

### "issue_comment" hook
If the ticket contains label "linked" and a comment exists on the issue with the URL of a ticket AND the new comment begins with "@developer", then:
* connect to freshdesk API and copy contents of comment as a new note to the referenced ticket.