# Table of Contents
* [Introduction](#introduction)
* [Structure](#structure)
	* [Projects](#structure)
	* [States](#states)
		* [Feature project](#feature-projects)
		* [Bugfixing project](#bugfixing-projects)
* [Working with Projects](#working-with-projects)
	* [Task creation](#task-creation)
	* [Traceable backlog items](#traceable-backlog-items)
***
# Introduction
Github’s Projects are used to keep the workflow catalogued, progress tracked, and task ownership visible to all contributors. One repository can have multiple boards created to organize different types of tasks within the project, from different system modules and sub-systems, to documentation and bug fixing. Each Project represents a Kanban-styled board which allows team members to organise their work in the form of task cards and states.

One of the most powerful features of Projects is integration with other Github's functionalities, such as the product backlog, milestones, roles management, etc. Not only this allows the team to automate the creation of traceable backlog items, manage task assignment, and visualise commits, pull requests and actions of developers, but also manage everything mentioned and more from one place, taking away the hassle of doing most of this digital “paperwork” manually.
***
# Structure

## Projects
The MIS project defines 3 distinct sub-systems which will be implemented over the course of the project. With these considerations, 4 boards were arranged to keep the development process tidy.

| Project      | Description                                                                               |
| -----------: |:-----------------------------------------------------------------------------------------|
| [MIS App](https://github.com/chalmersteknologkonsulter/MIS/projects/4) | This project concerns with the development of *iOS mobile application*, using Swift. |
| [MIS Backend](https://github.com/chalmersteknologkonsulter/MIS/projects/3)  | This project is focused on the development of the *backend* system which is mean to contain core logic for the webapp, as well as link both the mobile application and the website’s frontend for administrators. To be developed in Java / Java Spring (?) |
| [MIS Frontend](https://github.com/chalmersteknologkonsulter/MIS/projects/2) | This project concerns with the development of the web-based *frontend* component to visualise functionalities for administrators. To be developed in Angular. |
| [MIS Bugfixes](https://github.com/chalmersteknologkonsulter/MIS/projects/1) | The backlog of identified bugs for each sub-system. Uses an automated bug triage structure to assist with managing bugfixes and hotfixes. |
***
## States

***
### Feature project
All sub-system related projects are considered to be feature projects and should contain tasks that are linked to implementation of new features and creation of new releases. These projects use an automated Kanban template and use 5 states to keep track of the progress.

| State               | Description                                                                              |
| ------------------: |:-----------------------------------------------------------------------------------------|
| To do               | Tasks that need to be assigned and worked on. |
| In progress         | Tasks that are being worked on at the moment. |
| Needs review        | Tasks that have been worked on and need to be reviewed for merging. |
| Reviewer approved   | Tasks that have been reviewed and are now approved for merging. |
| Done                | Tasks that have been merged into respective branch and are completed. |
***
### Bugfixing project
Unlike other boards, this project is used to keep track of all identified bugs in one place, allowing to prioritise issues to solve the urgent ones as soon as possible. The board uses a bug triage template which uses 4 states.

| State               | Description                                                                              |
| ------------------: |:-----------------------------------------------------------------------------------------|
| Needs triage        | |
| High priority       | |
| Low priority        | |
| Closed              | |
***
## Working with projects

***
### Task creation

***
### Traceable backlog items

***