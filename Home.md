Welcome to the Foreman Pipeline wiki!

This is the original outline of the project:
* CI extension of existing Jenkins functionality with Dynflow:
  1. Dynflow checks Jenkins for pending tasks
  2. If pending tasks exist, let them finish
  3. Get final reports from Jenkins, (perform actions according to report) 
* We should be able to determine state of a task and if a task fails, we should be able to identify it and find out the cause of failure. 
* (Running scheduled tests)
* Repositories built with copr

Project aims to tackle following aspects:
* To increase tasks orchestration control which would result in quicker troubleshooting and make future tasks tweaking possible
* To improve testability and extensibility
