### Flexible SCRUM

![Dev Process Flow](http://highbridgecreative.com/img/Highbridge%20Dev%20Process.png)

### 1. Project Introduction / Workshop

After the project has been accepted, a project overview meeting will take place. One developer will be involved in the meeting in order to assist in workshopping the project (bring ideas to the project that may otherwise be overlooked by designers/project managers).

### 2. Comp Creation <--> Review Usability/Feasibility

The Project Manager and designers will determine project comps and use cases (UI/UX). Once an initial design has been created, a meeting will take place involving designers, developers, and project managers in order to determine the usability and feasibility of the comps/use cases.

### 3. Project Handoff

Once the final version of use cases (UI/UX) and comps are completed, the project is passed to the developers.

### 4. Use Case / Requirements Creation

At this point, the devs will review the use cases and comps to determine a robust set of requirements. 
_Note: for certain projects, use cases may need to be derived from the comps at this stage as well._

### 5. First Iteration Planning

At the beginning of the sprint cycle (every 7–30 days), a "Sprint planning meeting" is held.

The first iteration meeting will include:
* determining development environment setup. See [Development Environment Setup](https://github.com/highbridge/internal/wiki/Development-Environment).
* Trello setup (backlog/first sprint). See [Trello Lifecycle](https://github.com/highbridge/internal/wiki/Trello-Lifecycle)
* Select what work is to be done
* Prepare the Sprint Backlog that details the time it will take to do that work, with the entire team
* Identify and communicate how much of the work is likely to be done during the current sprint

### 6. Iteration (sprint)

The first week iteration of development begins (first sprint).

See:
* [Development Naming Conventions](https://github.com/highbridge/internal/wiki/Naming-Conventions---Code-Format)
* [Git Conventions](https://github.com/highbridge/internal/wiki/Git-Conventions)

Note: There will also be a brief daily meeting to discuss:
* What has been done since yesterday
* What the plan is for today
* Any impediments/stumbling blocks - If so, review with Project Lead Developer after meeting with the developers involved.

### 7. Test

Testing the code typically involves Ad Hoc testing at the early stages of the project, but may also include unit tests/stress tests later in the project timeline. Testing should occur later in the week (sprint).

### 8. Result

Testing results may determine whether the code will need to be revisited in the next sprint or can be completed by the end of the sprint. Developers should keep a record of their test results in order to present them at the end of sprint review.

### 9. Review (end of sprint cycle)

* Review the work that was completed and the planned work that was not completed
* What went well during the sprint? What could be improved in the next sprint?
* Show results to client (push to staging) if any completed work is available and can be displayed: _See [Project Migration](https://github.com/highbridge/internal/wiki/Project-Migration)_

### 10. Refine Reqs / Use Cases (backlog refinement)

The progress is reviewed by the project manager and developers to determine if any of the project scope has changed. If it has, the Use Cases / Requirements may be refined at this point.

### 11. Plan next iteration (Sprint planning meeting)

* Select what work is to be done
* Prepare the Sprint Backlog that details the time it will take to do that work, with the entire team
* Identify and communicate how much of the work is likely to be done during the current sprint
* Repeat Step 6-10 till project completion.

### 12. Final review

* Code cleanup
* Determine if anything has been left out
* Final testing (AD Hoc / Unit)
* Final review with project manager/client (staging)
* Prepare production environment: _See [Project Migration](https://github.com/highbridge/internal/wiki/Project-Migration)_

### 13. Production State

* Push code to production 

### 14. Maintenance / Feature Request

If any maintenance is necessary, or a new feature request has been requested, Repeat sprint cycle (Step 6-13).
