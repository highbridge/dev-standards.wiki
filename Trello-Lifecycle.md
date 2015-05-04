# Trello Workflow

The [flexible scrum lifecycle model](https://github.com/highbridge/dev-standards/wiki/Development-Lifecycle) in place follows this workflow:

1. Incoming requests are placed in the incoming/backlog list. 

2. Tasks are filtered into appropriate node: design, content or development.

3. Task is discussed and moved into sprint when it is currently being worked on or will be worked on during the current sprint. **The only one allowed to move a card to sprint is the person who will be actively working on the task throughout the current sprint.**

4. If a task is placed on hold, it should be given a due date and moved back to its appropriate list.

5. Once a task is complete it is moved to testing/review and is reviewed or thoroughly tested by the necessary party.

6. After review is finished tasks are moved to complete.

### Web Content Workflow

1. At the beginning of the project, content is audited and dumped into the Audit card.

2. Content is edited and compiled into a single google doc. The doc should have a table of contents. *Doc is referenced in the Edit card.

3. Once field structure is determined, a spreadsheet is created with each page and it's correlating fields. Existing content is created and the client is asked to provide anything remaining. 

# Trello List/Card Overview

### Card Labels
* Green: static (this card should never move from this list)
* Orange: content
* Blue: design
* Red: development

### Overview / Planning

Basic project information / Overview. 

 * Project Scope
 * Client Contacts
 * Deadlines / Roadmap
 * Access Information / Credentials

### Content

All content/assets for the site. This includes content provided by the client via any source (email, dropbox, drive, etc.) as well as content created internally.

* Dropbox
* Google Docs
* PDF
* Email: Log of emails that contained attached content.
* Audit: Initial audit of assets/copy. (web-crawled/manually aggregated).
* Change Request Log: Client requested changes are logged here.

### Design

All visual design related tasks and documents related to them. This includes the creative brief and any brand assets.

* Creative Brief
* Brand Assets
* UX / UI
* Print Based Projects
* Environmental Projects

### Development

All development tasks, this includes feature requests, planning/use cases, and any task that will ultimately be moved to sprint.

* Planning / Overview: Diagrams, Use Cases, Access Information, etc.
* Feature Requests: Each request should be a new list with a descriptive title.
* Task "x": A specific feature waiting for development. Depending on scope, these tasks may become git feature "branch".

### Sprint

Development / Design tasks that are currently **In Progress**. Tasks that are not being actively worked on should never be in this list.

### Testing / Review

Once development is complete on a task, and has been acceptance tested, the card is moved to Testing / Review. At this point, the developer/designer should comment on the card summarizing the work done and what is required for testing/review.

### Complete

Fully tested / reviewed and pushed to production tasks.