1. Introduction

a. Problem

This Employee Time Tracking SaaS application addresses the challenge of efficiently managing projects, tasks and time within an organization. It integrates project management functionalities with the added capability of tracking time through timesheets. This solves the problem of manual and disjointed time tracking, providing a streamlined solution for project management and time recording.

b. Goals/Aims of System

* Efficient Project Management: Streamline the process of project management by providing a platform that integrates task management and time tracking seamlessly.

* Accurate Time Tracking: Enable users to record time spent on each task with precision, eliminating the need for manual timekeeping and reducing errors.

* Project Timeline Visibility: Provide users with a clear view of project timelines, including planned completion dates and actual completion dates, aiding in better project planning and execution.

* Timesheet Generation: Generate comprehensive timesheets for projects, summarizing project timelines, task start and end dates and overall project completion information.

* Enhanced Productivity: Empower users to focus on project work rather than manual administrative tasks, improving overall productivity within the organization.

c. Target User

* Project Managers: Those responsible for overseeing projects and ensuring they are completed on time and within budget.
* Team Members: Employees contributing to project tasks and needing an easy way to track their time.
* Administrators: Personnel responsible for overseeing and managing the application at an organizational level.

2. Functional Requirements

a. User requirements

* Authentication:

- Authentication mechanisms should be in place to secure user accounts.

* Project Creation:

- Users can create new projects.
- Specify an expected completion date for each project.

* Task Management:

- Users should be able to create tasks within projects.
- Define expected completion dates for each task.

* Task Status Management:

- Move tasks between different stages (e.g., backlog, in-progress, completed).
- Capture the time a task is moved to the "completed" stage.

* Timesheet Generation:

- Users can generate timesheets for entire projects.
- Timesheets include project start date, intended end date, actual end date and individual tasks start and end dates.

* User Roles and Permissions:

- Differentiate between user roles (e.g., project manager, team member) with varying levels of access and permissions.

* Reporting and Analytics:

- Provide users with reports and analytics on project timelines, completion rates, and individual performance.


b. System Requirements

* Security:

* Implement secure authentication mechanisms.
* Use encryption for data transmission.

* Scalability:

* The system should be scalable to accommodate an increasing number of users and projects.

* Backup and Recovery:

* Regularly backup data to prevent data loss.
* Implement a recovery mechanism in case of system failures.

 c. Functional requirements

* Project and Task Management:

- Ability to create, edit, and delete projects and tasks.
- Assign tasks to specific users.

* Time Tracking:

- Automatic recording of the time a task is moved to the "completed" stage.
- Manual time entry for tasks.

* Timesheet Generation:

- Automatic generation of timesheets for projects.
- Inclusion of relevant project and task details in timesheets.

d. Non-functional Requirements

 Performance:

* The system should respond promptly to user requests.
* Handle concurrent users without significant performance degradation.

 Reliability:

* The application should be reliable, with minimal downtime.
* Implement error handling and logging mechanisms.

 Usability:

* The user interface should be intuitive and user-friendly.
* Provide user documentation for ease of use.

 Scalability:

* The system should scale smoothly as the user base and data volume increase.

 Security:

* Ensure data privacy and protection.
* Regularly update security protocols to address potential vulnerabilities.

 Compliance:

* Adhere to relevant data protection and privacy regulations.
* Ensure compliance with industry standards for time tracking and project management

3. User Stories

a. Scenarios/User stories

User Story #1
As a project manager, I want to be able to create a new project by specifying its name, description and an expected completion date. This allows me to initiate and plan projects efficiently.

User Story #2
As a team member, I want to create a task within a project. I should be able to provide a task name, description and set an expected completion date. This helps me organize and manage my tasks effectively.

User Story #3
As a team member, I want to move a task from the backlog to the in-progress stage. When I do so, the system should automatically record the current date and time as the task's start date. This ensures accurate tracking of task progress.

User Story #4
As a team lead, I want the ability to mark a task as completed. When I move a task to the completed stage, the system should automatically record the current date and time as the task's actual completion date on the timesheet.

User Story #5
As a project manager, I want to generate a timesheet for an entire project. The timesheet should include the project start date, intended end date, actual end date and a list of all tasks with their start and end dates. This provides a comprehensive overview of the project timeline.


4. Use Cases

a. Simple Use Cases (Correct actors, important use cases shown)

* Create Project

Actors: Project Manager
Description: The project manager creates a new project by providing a project name, description and expected completion date.

* Create Task

Actors: Team Member
Description: A team member creates a task within a project by specifying a task name, description and expected completion date.

* Move Task to different stage

Actors: Team Member
Description: A team member moves a task from the backlog to the in-progress stage, triggering the system to record the task's start date.

* Mark Task as Completed

Actors: Team Lead
Description: The team lead marks a task as completed, causing the system to automatically record the task's actual completion date on the timesheet.

* Generate Timesheet

Actors: Project Manager
Description: The project manager generates a timesheet for an entire project, including project start date, intended end date, actual end date and task details.

* Edit Project Details

Actors: Project Manager
Description: The project manager edits project details, such as the project name, description and deadline dates.

* Receive Task Deadline Notification

Actors: Team Member
Description: A team member receives a notification when a task assigned to them is approaching its deadline dates.

* View Project Details

Actors: Project Viewer
Description: Users with the role of a project viewer can view project details, including project name, description, tasks and timesheet information.

