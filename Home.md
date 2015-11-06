Basic design is as follows:

* Create an observer in freshdesk to look for status change to waiting on development
* That observer kicks off a webhook that sends the ticket# to node express endpoint
* That endpoint creates a new issue on the linked github repo
* The content of the issue is copied from the freshdesk ticket
* A new comment is added to the new issue on github with a URL linking back to the freshdesk ticket
* The original freshdesk ticket (via freshdesk API) is updated to reference github issue # (custom field on ticket)
* A new note is added to the freshdesk ticket with a link to the github issue.