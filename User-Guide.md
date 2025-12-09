This guide is supposed to give you an overview of all functionalities and how to use them.

# Description

This tool should support teachers during the organization and planning of extracurricular activities with a focus on project-days. Currently this tool is in a prototype-phase in which most functionalities haven't yet been implemented. In the list underneath you can get a quick overview of all planned and existing features. 

# List of planned and implemented functionalities

| Functionality | Status |
| --- | --- |
| Register as new teacher | TBD |
| [Login](#login) | Done |
| [Navigation](#navigation) | Done |
| [Create and update Projects](#projects) | WIP |
| [Sort Students into Projects](#sort-students) | WIP |
| Create and update Schedule | TBD |
| Create and update Tasks | TBD |
| Gain overview via Dashboard | TBD |
| Export Overviews as pdf | TBD |
| Export schedule as ics (calendar events) | TBD |
| German Localization | TBD |

# Functionalities

## Login

Before accessing the manager, you have to sign in via the login-form:

![Login](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_login.png)

Currently there is no way to register on the website, you need to be added directly into the database by the system-admin.

It's planned to later have registrations be possible but have an admin confirm new registrations via mail.

## Navigation

After login you are redirected to your dashboard and from there can navigate to the different pages using the sidebar and a drop-down menu in the top-right-corner:

![Navigation](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_navigation-overview.png)

![Sidebar](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_navigations-sidebar.png)

![Profile Navigation](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_navigations-profile.png)

## Projects

Projects are activities that are offered to students by a school during project-days.

Using this application you can create new projects, update existing projects and assign students to said projects depending on their preferences.

The current implementation includes the ability to create new projects, get a quick overview of the existing ones and let students select and update preferences.

### Overview

Using the overview you get a table with all existing projects, to see further details you can click on a project in the list which will open a page with the details of the selected project (detail-page not yet implemented).

Additionally you can manage the [sorting of students](#sort-students) here and [add new projects](#add-new-project).

![Project Overview](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_overviews-projects.png)

### Add new Project

To add a new project you need to press the button in the overview. This opens the following window:

![Add Project](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_add-project-room.png)

![Add Teacher to Project](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_add-project.png)

You have to select one room where the project usual meets and can select as many teachers as you want as responsible.

Planned fields that haven't yet been implemented include the following:
- Minimum amount of students
- Prerequisites to join
- External People
- Costs for students

### Assign Students

To assign students you need to follow a couple steps:

1. Open the registration

To open the registration page for the students just click the "Open Registration"-Button. Afterwards it should look like this:

![Open Registration](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-open-registration.png)

2. Let students register via /registration

Students can now register for projects by first providing their name and class and then selecting preferences. They get an access-code that they can afterwards use to update their preferences:

![Registration Step 1](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-student-view1.png)

![Registration Step 2](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-student-view2.png)

![Registration Selecting Preferences](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-student-view3.png)

If a student forgets their access-code the admin can simply check via the student-overview.

3. Close Registrations

While registrations are open you can see how many students are interested in each project. To be able to assign the students you then need to press the "Close Registration"-button again.

![Projectlist during registration](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-projectlist.png)

4. Sort the students

To sort the students click on the "Sort Students"-button. This makes the server assign all the students to projects using their preferences, trying to ensure all students get one of their preferences and as many as possible their number 1. Afterwards the page will look like this:

![Project-list after sorting](https://github.com/Xeldlie/pd-manager/blob/main/wiki-images/user-guide/pt_registration-aftersorting.png)

# What is planned

- The administrators can change the amount of preferences a student can select (min. 3)
- Teachers are able to add and remove students from their projects
- If a project is cancelled the students can be redistributed automatically or manually
- Teachers can create lists to track things and make notes for their projects
- A task-list where teachers can see what needs to be done, who is responsible for what, etc.
- A schedule to plan which teacher supervises which project at what time
- An attendance list for each project where teachers can mark students as absent, sick or present
- A dashboard to get a quick overview of open tasks, assigned projects and upcoming events
- Settings where admins can activate and deactivate the different tools depending on the needs of their school

If you have any questions, remarks, etc. feel free to contact me: [ct276@stud.uni-heidelberg.de](mailto:ct276@stud.uni-heidelberg.de)




