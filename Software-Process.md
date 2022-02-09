# Overview
UVR software development follows a agile scrum1
methodology. This is to keep clear communication and keep members on
a motivated on a timeline to finish there tasks. Development is
broken up into 4 week long sprints2, with stand-ups at the
beginning of every subsystem or project meeting.  During the standup
members say what issues they’ve been working on and give an update
on there progress, leads will write everything said in meeting
minutes and update OpenProject if the member hasn’t done so.  After
the standup leads will over the sprint board show the sprint board
and discuss the open issue and overall progress. After discussion
ends the software portion of the meeting is over. 

For this first meeting of the sprint there is about 30 minutes for discussion for new issue creation. When ever a member takes on a a new task or issue they will set a concrete goal to be accomplished by the end of the sprint. If they think they can't complete the task with the 4 week window the issue should be broken down more. For the last there is a retrospective. The retrospective includes taking about issues that need to spilled over into the next sprint and member debriefs on the sprint. 

During the Sprint each issue will go through the same process shown in the diagram below

![Issue Cycle](https://github.com/UVicRocketry/Onboarding/blob/main/pictures/softwareProcess/issuecycle.png)
Yellow and light blue are the leads while red and dark blue are done by
members.

The red step (Designing, developing and testing) is to be done by
the member(s) assigned to the issue. Multiple people can collaborate
in this step and it is encouraged that if members are stuck they
should go ask the project lead, subsystem or other knowledgeable
member on discord. Once the issue has been tested it can be submitted
by the assigned member by making a pull request. Then issue can be
moved to developed in the github project board, Another member on the
project will then review the issue and suggest, this review step is
not necessary for small projects (less than 2 members). After all
review suggestions are addressed the reviewer can move the issue into
reviewed. Finally the leads can review the issue and merge the
changes into main.

# General Workflow

Forsoftware related tasks everything starts in OpenProject and will end
in Github with a Pull Request. In this section I will walk you
through how to do these things for UVR.
All tasks are first assigned in OpenProject so the lead can track
your process at meetings. Once you have a task assigned to you go to
the github and assign yourself to the same issue. After that you can
start committing to do that you will create a branch and can start
developing. Once you have finished that issue you will create a pull
request and fill out the devNote in the open project

# Github 
Main things to look for are repository's, issues, and project boards. 1 branch per issue.

## Naming Standards

### **Issues**
Similar
standards to CAD naming. However rocket and non-rocket project have
one key difference. The dash is missing between the subsystem and 
Project Name.

_Rocket Issue:_
![Rocket issue naming ](https://github.com/UVicRocketry/Onboarding/blob/main/pictures/softwareProcess/SoftwareissuediagramRocketspecific.png)
_Non-rocket Issue:_
![Non-rocket naming](https://github.com/UVicRocketry/Onboarding/blob/main/pictures/softwareProcess/Softwareissuediagramnon-rocket.png)

### **Branches**
Branches are to be named almost exactly the same as issues expect they exclude the description at the end.

Example: 


Issue name: **X1-AV-1** Main loop error checking 
 
→ 

Branch name: **X1-AV-1**

### **Pull Requests**
Pull requests are named exactly the same and the issue it originated from

## The Board
Sprint Boards are to be maintained by project leads and subsystem leads. 

The boards are broken down into 5 column which are shown in the
screenshot below
![UVR Github Project Board](https://github.com/UVicRocketry/Onboarding/blob/main/pictures/softwareProcess/TheBoard.png)
### Moving Issues 
* Todo → In Progress:
	If assigned member has created a
* branch for the issue 

* In Progress → Developed
	Assigned member has created a pull request
* Developed → Reviewed
	If assigned member has addressed all of reviewer’s suggestions then the reviewer can move issue to 'Reviewed’
* Reviewed → Done
	If lead has merged the change into the main branch
	(everyone should rebase after this step to get the change on their branch if an important feature)

## Contribution

You can either read through this or watch this video: [https://www.youtube.com/watch?v=2ITdHWdOt40](Github Tutorial)

Before starting to
contribute make sure you have a location to store all your repository
on your local machine in a place you will remember. Once you have
created this folder you can start contributing. 

Start by going to
your terminal and navigating to that folder you use to store all your
UVR repositories. To do this  use the `cd` command or if you’re on
windows you can navigate to the folder in your file explorer and type
cmd (see figure below)
![Cmd through file explorer ](https://github.com/UVicRocketry/Onboarding/blob/main/pictures/softwareProcess/contributingcmd.png)
You can now clone the repository, to do this you’ll need the url
which you can find on the repositories page by clicking on the green
button that says code.
![Click to copy url ](https://github.com/UVicRocketry/Onboarding/blob/main/pictures/softwareProcess/cloneRepo.png)
now in the terminal window you can run the command 




`>git clone <repository url>`



This will generate a
local copy of the repository on your computer.  

Now you can create
your branch, but before you do notice the name of the branch your
currently on, this is the master branch a you will need use this name
in order to push your changes later.

### Quick list of commands needed to contribute
**Create Branch**
1. `> git checkout main` 

2. `> git pull`
3. `> git checkout -b <branchname>`

****Committing ****

5. `> git status` (tells you whatfiles have been edited)
6. `> git add <filename>` (doall files with a .)
7. `> git commit -m` ‘write your commitmessage’
8. `> :qw` to get out of vim mode




**Creating a pull request**

9.  `> git push  -u origin <branchname> (publish branch)`
10. Go to github login to your profile
11. Go to the repository your commiting to 
12. Click the green “compare and pull request”

******Updating your branch******

13. > `git checkout main`
14. `> git pull`
15. `> git checkout <your branch name>`
16. `> git pull origin main –-rebase`
Do this every time before you start working on a issue or when your project lead tell you to.
