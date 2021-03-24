# 05/03/2021
## Topics to discuss:
* Group name
* Contacts if needed?
* How are we going to organise ourselves?
* ESCE Team agreements: [https://canvas.auckland.ac.nz/courses/62451/files/6190393?module_item_id=1099550](https://canvas.auckland.ac.nz/courses/62451/files/6190393?module_item_id=1099550)
* Project idea

## A1: The repository should have the following:
* brief  project  description  (include  your  team  name and  a  note  that  this  project  is associated with the University of Auckland SOFTENG 701)
* license 
* README
* Contributing guidelines
* Code of conduct 
* wiki
* initial list of tasks (documented as issues)

## Deadlines:
* 22 March in class: project demos
* 25 March 11:59pm: deliverable due
* 1 April 11:59pm: peer review due

## Project Discussion
* API consumption application is well accepted by many members of the group
* Want a topic where it's easy to organise our workflow

## Actionable tasks
* Send basic ideas to Kelly for feedback today
* Go off and research more into APIs for our current ideas - APIs may not provide what we want
* Meet on Monday, poll for time
* Iron out creases in Kellys office hours
* No meetings on weekends as people could be working


# 08/03/2021

## Topics discussed:
* Review of APIs we could use

## Things that Lucas thought of when creating the repo which we should discuss:
* License type - I chose Apache2.0 for now 
* Decide on a set of labels to use to organize issues (see link in assignment brief - page2) 
* Creating an issue for documentation (see assignment brief - page 3) 
* Approving Issues process (see assignment brief - page 3) 
* Structure of the Wiki 
* I have temporarily named the repo assignment1 - we can change it later
* Code of conduct?

## Review of APIs we could use:
* Social media sites/big companies require an authentication scheme in order to gain access - could be a bit difficult but not as difficult as we might have first thought

* Final idea - “Trello Board”  todo app
* Less development risk considering the time frame
* Features listed on the [Project Ideas doc](https://docs.google.com/document/d/1wb2hCYISeIBcehAvB3NYxTLHkvorLRgPxdvVBjzMybs/edit)

* Mentor matching at the bottom of the Project Ideas doc

## Actionable tasks:
* Setup the repo for REACT - Yuno
* Fill out whether you’re experienced or not in web development (Mentor Matching)
* Creating a mock-up design - Tessa, Xinyi, Alex, Sarah, Evan, Francis, Dong-Mei.
* Code of Conduct - Isaac
* Licenses research - Daniel Dowling
* For each task, make an issue on Github
* Think of a group name
* GitHub Wiki - Lucas

# 10/03/2021

Minutes taker: Yuno Oh

* Repo has been set up with react + npm
* Reviewed mockup designs
   * Francis - Design using Figma
      * We like the colour scheme, layout and overall design.
   * Well modularised, easy to break up work
      * Maybe need some way to schedule tasks into the future
   * Tessa
      * Another simple design using pictures instead of cartoons/drawings
   * Alex
      * Bottom bar to play Spotify, display current task info
         * Consistent with how Spotify does it
      * Need to be careful about putting too much information here
   * Data analytics/stats about tasks, e.g. time spent on each task
   * Column labels similar to Trello
   * Suggested tasks
   * Keep the focus on the task instead of the app
      * Use a modal
      * Keeps consistency between views
   * Login page needed
## Summary / Features
* List of tasks, organised into columns (like Trello)
   * To do tasks all in one column (with ones doing today at top)
   * Way to add a task
   * Click tasks to see information / edit / delete
* Login
   * Register option
* Started task view
   * big popup timer
   * Task info?
   * Potentially built-in Spotify player
* Dashboard
   * Current todo tasks
   * Someway to start a task
   * Stats/goals
   * Potentially built-in Spotify player
* Landing page / introduction page
   * Greeting
   * Link to dashboard
   * Todo/today’s tasks
* Bottom bar Spotify player
   * Keep as a nice-to-have
* Code of Conduct
   * Completed but needs to be put into repo
* Licenses
   * Apache 2.0 seems fine
   * License breakdown doc explains things
##  Actionable tasks
* Refine design/features that we want
* On Friday, we will create and assign issues

# 12/03/2021

Minutes taker: Daniel Dowling

## Topics to discuss
* Group Name
* Refined Mock-ups
* Splitting up the team to work on features
* Git Workflow

## Mockups
* Want to pick one to base our design off and build upon it/add features from the other design to it. 
* Vote on a base design held - Francis’ is the winner
* Will then go through the design, make a list of ‘must-haves and not’s, and see what features we want to take from the other design
* Mockups - Tessa
   * https://www.figma.com/file/dPAxJIcdKQal6spisufEpa/701-Desktop-design?node-id=0%3A1
   * Taskbar/navbar would make adding new features easy.
* Mockups - Francis
   * https://www.figma.com/file/NMHU4VarHNtHIsJCR6SBPL/701-new?node-id=0%3A1
   * Like the look and feel of Francis’ 
   * Sidebar good - reminds of GitLab, seems easy to add pages to. 
   * Transition between pages - if we add a calendar feature, it would be as a separate view. Button travel is good but might be hard to add/expand on 
     new features
## Changes
* Sign up page probably shouldn’t have email; it might be out of scope. You can easily add google log-in with firebase (easy). Only use Google login?
* Replace home and task buttons with a navbar.
* Addition: Saving how long you’ve done each task (for stats)
* If we don’t integrate stats, goals and Spotify modules, then we can just increase the size of the ‘today’s task’ and current task modules or add an image. 
* Navbar alternative display, don’t have it there all the time but include a button in the bottom corner that brings up some kind of navbar (e.g. a radial expansion or something else).
* Don’t currently have the functionality to add columns to the task list view. 
* Tasks automatically move between columns on the task view, but it would be nice to have drag and drop functionality. 
* If we merge ‘to do’ and 'Today's tasks’ could have an ‘Urgent Tasks’ column. Or back-log tasks could be ordered by end-date/urgency. 
* Or could add a different column, like in-progress tasks. 

Start Dates 
* Can change start dates of tasks in order to prioritise tasks, make them ‘appear’ in the to-do column?


Where tasks go when they’re finished?
* Deleted?
* Or having an archive of tasks? It allows us to see more statistical information from the task and allows the user to go back to it. Could just have a ‘recently completed’ task column. Separate view? 

New Task ‘button’ independent from any particular view. Pop-up/modal. Included in the navbar, instead of in a page’s content? 
* Initial scope: tasks always go into the backlog when created.


Desktop/mobile design, discussion on whether or not we want to make a desktop app or web app. The web app would need to be responsive to both desktop and mobile. If we don’t want to worry about needing a mobile view, it could force the phone app to be a landscape web app. 

Decision: Stick to a web app. Mobile app design should be included in the scope but might not be completed. 

## Assigning Tasks: 
* Divide the group into smaller groups to work on the ‘big’ features. 
* Full team meetings twice a week in order to see progress. 
* Will need teams on front-end, interfaces/back-end
* Teams assigned in the app design document. 
* At least one ‘experienced’ person in each team.
* Details of sub-groups in the App Design List

## Actionable Tasks:
* Meet with sub-groups and start working on your tasks
* Tuesday is our next meeting as a larger group

# 16/03/2021

Minutes taker: Daniel Kim

## Topics to discuss: 
* Current progress
* Issues with individual tasks
* Blocks
* Deadlines for all tasks

## Current Progress
* Firebase team has complete the database and has the majority of the methods to access the database up on GitHub
* Still needs to be merged into the main branch
* The Login page is done mostly. It just needs to be linked up to Firebase once the pull request for Firebase to be merged with 
* Login page team is now looking into making sure other parts of the application cannot be accessed if not logged in
* Welcome dashboard, too, is almost complete. Still, some work is required in order to get today’s task showing on the page
* Welcome dashboard also needs to be connected to Firebase
* Names of users cannot be seen on the welcome dashboard
* Names should be stored with users in Firebase
* Asset’s navigation is complete
* Timer modal team has been able to make progress in terms of making the modal and creating the layout of the component. The functionality must be implemented.
* New task team has created the component which allows users to add/create tasks; this just needs to be linked up to Firebase.
* CI/CD team is working on making linting checks a part of the repository, considering using Github actions to do this

## Actionable Tasks:
* Make sure to have each task assigned to each sub-group completed by Friday this week
* Friday will be our meeting to wrap things up and be ready for demo
* Make sure to ask if you are unsure of what needs to be done.

# 19/03/2021

Minutes taker: Daniel Kim

## Topics to discuss: 
* Current progress
* Issues with individual tasks
* Blocks

## Current Progress
* Majority of the team could not finish their sub-groups tasks
* New deadline was pushed till early Sunday to finish all tasks
* Nobody is currently blocked by others
* More communication between groups need to occur to ensure that all tasks are orchestrated correctly
* Majority of tasks require each subgroup to connect their work to FIrebase
* Decided that after this meeting, time will be dedicated for people to be able to talk with the Firebase team to complete connecting with Firebase.
* Decided that subtasks would not be included in our demo launch due to having no time to do so

## Actionable Tasks:
* Make sure to have each task assigned to each sub-group completed by Sunday this week
* Sunday will be our meeting to wrap things up and be ready for the demo
* Make sure to ask if you are unsure of what needs to be done.

21/03/2021

Minutes taker: Daniel Kim

## Topics to discuss: 
* Current progress
* Issues with individual tasks
* Blocks
* Assign presenters for the demo on Monday

## Current Progress
* Majority of the team is finished with their tasks
* Taskboard just needs to add finishing touches
* Task board also needs to merge with main
* Decided that Dong-mei and Daniel will be doing the presentations
* Any changes past 10pm will not go into the demo on Monday

## Actionable Tasks:
* Meeting on Wednesday to discuss any changes we need to make in terms of the repository

24/03/2021

Minutes taker: Daniel Kim

## Topics to discuss: 
* Clean up tasks for the repository
* Who will be assigned what task

## Current Progress
* Discussed what current tasks need to be done before handing off our repository to another group
* Assigned each task to group members/ subgroups (this can be viewed [here](https://docs.google.com/document/d/1LFJqLJMNNyuFpVLNnKw8g4ZSebiqrqFMQxSvDsaXR-c/edit))
* Tasklist view team still needs their pull request to be accept in order to push into main

## Actionable Tasks:
* Meeting on Thursday in order to finalize our repository and send the link on CANVAS

