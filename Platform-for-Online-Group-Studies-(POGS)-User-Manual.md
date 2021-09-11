# About POGS 

The Platform for Online Group Studies (POGS) is a tool for developing and conducting online experiments involving group collaboration. It allows researchers to easily design various types of tasks, manipulate group communication structures, and support group processes with collaboration tools and bots. Researchers can run a set of tasks in various configurations and collect individual- and group-level data simultaneously within a single platform. Sessions created using POGS can be easily accessed via a web browser, allowing researchers to recruit anyone with internet connection.  

The development of POGS has been supported by the U.S. Army Research Laboratory and the U.S. Army Research Office under grant number W911NF-15-1-0577. 

### Contributors 

- [Young Ji Kim](https://www.comm.ucsb.edu/people/young-ji-kim) (ykim@comm.ucsb.edu)
- [Johannes Bachhuber](https://www.linkedin.com/in/johannes-bachhuber-7a56a785/?originalSubdomain=de)
- [Carlos Botelho](https://www.linkedin.com/in/carlosbpf/?originalSubdomain=br)
- [Noah Friedkin](http://friedkin.faculty.soc.ucsb.edu/)
- [Yeonjeong Kim](http://www.yeonjeongkim.net/)
- [Thomas W. Malone](https://cci.mit.edu/malone/)
- [Ashwini Patil](https://www.linkedin.com/in/ashwini-c-patil/)
- [Santha Meena Ramamoorthy](https://www.linkedin.com/in/santhameena/)
- [Ambuj Singh](https://sites.cs.ucsb.edu/~ambuj/)
- [Chandana Upadhyaya](https://www.linkedin.com/in/chandana22/)
- [Anita Williams Woolley](https://anitawoolley.com/)
- [Min Jian Yang](https://iea.ece.ucsb.edu/people/minjian-yang)

*Author Note*: Young Ji Kim is the primary author of the user manual, and questions about POGS or the user manual can be sent to ykim@comm.ucsb.edu. Other contributors are listed in alphabetical order. 

### Citation 

To cite POGS, please use the following:

> Kim, Y. J., Bachhuber, J., Botelho, C., Friedkin, N., Kim, Y., Malone, T. W., Patil, A., Ramamoorthy, S. M., Singh, A., Upadhyaya, C., Woolley, A. W., & Yang, M. J. (2020). *Platform for Online Group Studies (POGS) User Manual.* https://github.com/CCI-MIT/POGS/wiki/Platform-for-Online-Group-Studies-%28POGS%29-User-Manual 

# About This Manual

This document aims to give a broad [overview of POGS](#systemOverview) and provide a basic [tutorial](#tutorial) for users on how to create a study from beginning to end. Throughout the manual, **user** refers to a researcher who uses this system for administering online laboratory experiments for their research studies (we will use terms **researchers** and **users** interchangeably). We use **subjects** or **participants** to refer to individuals invited to participate in a study run on POGS.

# System Overview <a id="systemOverview"></a>

POGS provides a general and flexible framework for conducting online experiments involving synchronous collaboration on a set of tasks by a group of humans and non-human agents. The software contains functionality to configure, schedule, run, and monitor sessions, and analyze task performance results. Participants can complete multiple tasks sequentially or simultaneously, depending on the configuration chosen by the researcher. The system supports various task types, including collaborative typing similar to Google Doc, multi-player games (e.g., sudoku, whac-a-mole, coordination games), multiple-choice tests, and survey. The software also provides several communication and collaboration tools, such as a text chat functionality, a to-do list, and a voting tool, configured by the researcher for some or all of the tasks to be administered. POGS is designed to support sophisticated research designs that involve the collection of both individual-level and group-level data. For example, a researcher can administer a pre-test questionnaire (completed independently), a series of collaborative tasks of various types (completed by a group), and a post-test questionnaire (completed independently) within a single platform without routing participants to different sites. 

Participants can join a session hosted on POGS from anywhere as long as they have reliable internet connectivity. Participants who sign up for a study usually receive a unique URL to a session, which starts when a set number of invited participants have logged in to the system. We recommend using the most updated version of **Chrome** browser to access the session. Once a session starts, participants are automatically led to complete the scheduled, timed tasks. Input from all group members are synchronized through the progression of the tasks and visible to all members.  

The core software is written in Java using the Spring Framework for the backend and JavaScript for the browser frontend. 

# Tutorial <a id="tutorial"></a>

We will now describe how to design and run a study using POGS.  

### Table of Contents

1. [Create a Research Group](#createResearchGroup)
2. [Assign Users to the Research Group](#assignResearchGroup)
3. [Create a Study](#createStudy)
4. [Set Task Plugin Configurations](#taskPluginConfig)
5. [Learn the Types of Existing Task Plugins](#taskPluginTypes)
6. [Create Tasks](#task)
7. [Assign Tasks to a Task Group](#taskGroup)
8. [Create a Session](#session)
9. [Run a Live Session](#runLiveSession)




## 1. Create a Research Group <a id="createResearchGroup"></a>

The first step after login is to create a research group. If you would like to join an existing research group, you can [add yourself to that research group](#assignResearchGroup) or others who will run the study.

To create a new research group click **Admin** and then **Research groups** (as shown in the screenshot below). Then, click **Create New Research Group**. Enter a group name and hit **Create Research Group**.

![Admin menu](images/adminMenu2.png)

## 2. Assign Users to the Research Group <a id="assignResearchGroup"></a>

To add a particular user to an existing research group, go to **Admin** and then **Users**. Select the user's first name, last name, or email address. It will open the **Edit user** page. On this page, under **Research groups**, make sure that the research group to which you want to add the user has been selected in the right box under **Chosen groups**. Clicking on the name of the research group will move the research group to the right box. You can undo this action by clicking on the name of the research group again. After finishing editing, click **Save user**.

![research group](images/researchGroup.png)


## 3. Create a Study <a id="createStudy"></a>

Technically speaking, in POGS, a study simply refers to a collection of sessions. Researchers can create a study to group all the sessions of the research project. In some cases, researchers may create a study to group sessions for one of the experimental conditions, if applicable. This decision is up to the researchers. Note that different features of study conditions can be configured at various levels such as [task plugins](#taskPluginConfig), [tasks](#task), or [sessions](#session). For example, if you would like to vary the availability of communication channels across groups, you can enable a communication channel (e.g., text chat) in one session and disable in another session. If you would like to vary that across tasks within the same group, you can turn on or off the chat for each task. More on this later.   

Each study is associated with a research group. Only users associated with the same research group(s) can see the configurations and data for the study and its associated sessions. 

To create a new study, go to **Studies** on the top menu and click **Create new study**. To edit an existing study, click the study's name under **Study name** and click **Edit study**.

![session edit](images/sessionEdit.png)

The **Edit study** page has the following fields:

- **Study name**: A short title of the study. This title is shown on the admin menu page under **Studies** and is not visible to the study participants. 
- **Description**: A more detailed description of the study.
- **Session prefix**: This is a prefix that will be applied to all sessions associated with the current study. The prefix contains letters and/or numbers without spaces or special characters.
- **Research groups** - Members of the research groups in the **Chosen groups** have permission to see and edit the study. 

> *IMPORTANT*: Make sure to include at least one of the research groups you or other users of your team are associated with; otherwise, you will not be able to edit this study after saving.

To save the changes, click **Save study**. Or hit **Cancel** to undo any unsaved changes.

## 4. Set Task Plugin Configurations<a id="taskPluginConfig"></a>

After creating a study, you need to set up tasks for the study. Every task in POGS has a specific task plugin associated with it, and **you should create a task plugin first before making a task.** Task plugins provide ways to customize the tasks you want to use in your study. Each task must use one of the available task plugins, but if you are going to build your own plugin, you can do so following the [developer manual for task plugins](https://github.com/CCI-MIT/POGS/wiki/Working-with-Plugins). All the task plugins can be seen by clicking **Admin** on the top menu bar and then **Task plugins**.

![Admin menu](images/adminMenu2.png)

Once you click **Task plugins**, you will see a list of currently available task plugins. Refer to the [section on the type of task plugins](#taskPluginTypes) for the detailed descriptions of various task plugins. We recommend you check these descriptions of existing task plugins as you decide on specific configurations for your tasks. 

When you try to create a new configuration or edit an existing configuration, you will see a page like this.

![survey plugin](images/surveyPlugin.png)

> *IMPORTANT*: In general, we recommend creating a **new configuration** for your task so you can avoid editing the existing configurations other researchers may be using. When creating a new configuration, you may refer to a sample configuration similar to the configuration for your task. If you can use an existing task plugin configuration as-is, you may not need to create a new configuration. In this case, simply remember the configuration name and add it to your task. See the [task section](#task) for more details.

To create a new configuration, first, enter a short, descriptive **Configuration name** and have the name noted. You will need this configuration name when you create a task. 

Checking the box for **Use override scripts** will open options to add three types of **executable scripts**: **Script to run before work**, **Script to run after work**, and **Script to score**. Details on creating and using these scripts are described in the [developer manual for executable scripts](https://github.com/CCI-MIT/POGS/wiki/Working-with-Executable-Scripts). Briefly, a **Script to run before work** allows you to incorporate information available at runtime into subsequent tasks (e.g., based on the roster of users, have a task that forces turn-taking among users); a **Script to run after work** allows you to incorporate information available after task execution into subsequent tasks (e.g., displaying subject attributes such as gender and education gathered from an earlier survey task during subsequent tasks); and a **Script to score** allows you to use algorithms to score task performance during a live session (vs. after session).

**Dictionary** can be specified if you want to use a dictionary (a set of keys and values) to score tasks. 

We will now briefly describe several built-in **task plugins** and how to use them. 

## 5. Learn the Types of Existing Task Plugins<a id="taskPluginTypes"></a>

### General Typing (typingEtherpadPlugin)
***typingEtherpadPlugin*** allows a group of participants to type simultaneously, similar to Google Docs. It can be used for tasks that involve collaborative typing, writing, and brainstorming. 

### Specialized Typing (typingInColorsPlugin)

***typingInColorsPlugin*** is designed to support a particular type of typing tasks with more coordination complexity. Specifically, it is used for tasks that show passage where words are shown in various colors, require participants to choose one color, and ask them to type in the workspace only the text in their selected color.

Here's an example of a configuration setting in the system:

![typing in colors plugin](images/typingInColors.png)

Here's what participants see in a live session:

![typing in colors subject view](images/typinginColors_subject.png)

### Equation Typing (equationTypingPlugin)

***equationTypingPlugin*** is designed to support a brainstorming equation task in which participants have to type equations according to specific rules (e.g., an equation that sums to 10 using a set of digits). 

Here's what participants see in a live session:
![equation typing subject view](images/equationIndependent.png)

There are two execution modes in this plugin: **independent** and **interdependent**. The interdependent mode imposes a turn-taking rule among participants (one entry by one participant at a time and the turn is randomly assigned). In contrast, the independent mode does not impose any restrictions.



### General Survey (surveyPlugin)

***surveyPlugin*** supports a questionnaire task. Six types of questions can be created using this plugin.
 
* **Introduction**: To add a brief text in the task 
* **Short answer**: To ask a short open-ended question 
* **Multiple choice**: To ask a closed-ended multiple choice question
* **Select**: It is similar to the multiple-choice type, but choices are presented in a dropdown form.
* **Checkbox**: To ask a question where multiple options can be checked
* **Radio table**: To present a table of columns (e.g., statements) and rows (e.g., answer choices). It is typically used to present survey scales.  

Also, you can insert variables to pipe the current session's subject names and task names. 

Currently, there are six variables: 

* **${allTeammates}**: To render display names of all teammates
* **${otherTeammates}**: To render display names of all teammates other than the current subject
* **${lastTaskName}**: To render the name of the last task
* **${allTasksNames}**: To render names of all tasks in the session
* **${otherTasksNames}**: To render names of all tasks other than the current task
* **${sessionName}**: To render the session suffix.

Here's an example where a researcher used **${otherTeammates}** to use a network-type question:

![survey variables](images/surveyPlugin_var.png)

In a live session, all the other group members' names for the current session will be added in separate rows.

### Specialized Survey (surveyTwoAnswersPlugin)

**surveyTwoAnswersPlugin** is explicitly designed to add coordination complexity to group problem-solving tasks that use the multiple-choice question format. In typical problem-solving tasks (e.g., a set of questions with multiple answer options), a question item is accompanied by a single answer field. In the task supported by **surveyTwoAnswersPlugin**, a question is followed by two answer fields, each of which must be answered by different individuals. When a user attempts to choose an answer in the first answer field, the second answer field is blocked for this user, and it must be answered by another user in the group (see a screenshot of the participant's view).

![survey two answers](images/surveyTwoAnswers.png)

### Qualtrics Survey Embedding (qualtrixPlugin)
Using ***qualtrixPlugin***, you can embed a survey made in Qualtrics into a task created in POGS. Note that every task in POGS is timed, and we recommend allowing sufficient time to complete the survey.
 
![qualtrics](images/qualtrics.png)

### Memory Game (memoryGridPlugin)

***memorGridPlugin*** is used to support a game where participants see words randomly popping in an empty grid for a few seconds and disappearing and then, on the next page, get asked to place the words they saw in the correct cell of the grid.

For example, participants see an animation like this,

![memory primer](images/memoryGridMoving.gif)

and then fill the grid on the next page.

![memory task](images/memoryGridMain.png)

The number of rows and columns is configurable. The advanced setting also supports assigning different colors per column and requiring participants to fill only the column of their assigned color. 

![memory task color](images/memoryGridColor.png)

### Sudoku (sudokuPlugin)

**sudokuPlugin** is used to auto-generate a sudoku puzzle. Alternatively, researchers can create their own sudoku puzzles by entering numbers using this plugin. To let the system auto-generate a sudoku puzzle, select the difficulty (easy, medium, hard, or very hard) and hit **Create**. Positive numbers in the cells indicate the numbers that will appear filled or read-only in the actual task during live sessions. For the cells that will appear to be empty or filled by participants, enter numbers (answer keys) in negative. These numbers will not shown to participants in the live session but will be used for scoring.

For example, the configuration below 

 ![sudoku setting](images/sudokuCreate.png)
 
will result in the sudoku puzzle that looks like the following in a live session. 
 
 ![sudoku live](images/sudokuLive_whole.png)
 
### Whack-A-Mole Game (wackamolePlugin)
***wackamolePlugin*** generates a multiplayer whack-a-mole game. In the configuration setting, you may set the number of rounds, the length of time during which a mole is visible to subjects, the max number of moles at a time, and click delay. 

 ![whack a mole live](images/wackamoleLive.png)

### Minimum Effort Game (minimumEffortPlugin)
***minimumEffortPlugin*** supports the minimum effort game, a coordination game where players simultaneously choose a number representing their effort. Each player's payoff depends on their effort level and the smallest effort selected by the group. 

Participants see a table that describes the payoff rules and then options (a set of numbers) to choose. After making a choice, they learn how much they earned from the previous round.

 ![minimum effort live](images/minimumeffortInstructions2.png)


## 6. Create Tasks <a id="task"></a>
After deciding which **task plugins** to use for your tasks and configuring them, you will create **tasks**. 

Under **Tasks**, click **Create new Task**. You will see the **Edit task** page. This page consists of multiple sections: basic, pages (intro, primer, interaction), communication, collaboration, and research groups. We will go through each of these sections below. 


### Basic

- **Task Name**: Add a descriptive task name. This name is used in the data export files.
- **Task Plugin Type**: Add the task plugin type you will be using for this task. E.g., surveyPlugin
- **Task Plugin Configuration**: Add the name of the task plugin configuration you created in the previous step. The dropdown list will be filtered after selecting the task plugin type to show only the configurations that belong to the chosen task plugin type.
- **Solo Task**: Checking this option will make the current task executed in a solo mode (i.e., a single individual works alone). All current session members will perform the current task simultaneously but they will not see other members' work. Each participant's work is saved separately.
- **Should Score**: Checking this option will run a task scoring algorithm after task completion. If you will use a task scoring algorithm to score tasks, you must set the algorithm in the [task plugin configuration step](#taskPluginConfig).

![Admin menu](images/editTaskBasic.png)

### Pages
A researcher can use up to three browser pages in sequence to construct a **task**: **Intro**, **Primer**, and **Interaction**. 

- **Intro**: It is an optional page to display task instructions.
	- **Intro Page Enabled**: Check this box to enable the **Intro** page.
    - **Intro Text**: Add content of the **Intro** page.
    - **Intro Time**: Add the duration of the **Intro** page in seconds. 


- **Primer**: It is an optional page to display task instructions or task stimuli. If both **Intro** and **Primer** are enabled, **Primer** follows **Intro**. Tasks using ***memoryGridPlugin*** use a **Primer** page to display the grid of words to be recalled. **Primer** is also useful for breaking up long instructions into two sequential screens (e.g., the first part in **Intro** and the second part in **Primer**)
   - **Primer Enabled**: Check this box to enable the **Primer** page. 
    - **Primer Text**: Add content of the **Primer** page.
    - **Primer Time**: Add the duration of the **Primer** page in seconds. 
    - **Primer Video Should Autoplay Muted**: Check this box if there is a Youtube video embedded in the **Primer** page, and you want it to be auto-played in sync at page load. The autoplay only works if the sound is muted due to restrictions on Youtube. 

- **Interaction**: The **interaction** page is mandatory. It is where the **task plugin** will run and where the actual **task** will be executed.
    - **Interaction Time**: Add duration of the **Interaction** page page in seconds. 
    - **Interaction Widget Enabled**: If checked, you can add some content (e.g., a reminder of the task instructions) in **Interaction Text**, which will be displayed on the left side panel of the main task work page (see a screenshot below).

 
![task interaction live](images/taskInteractionLive.png)

### Communication
The communication configuration can be set to allow users to communicate with their teammates during the current task. If the communication feature is enabled, in a live session, the main task work page features a chat window on the right-side panel (see the image above and notice the "**Group chat**" box).

The configuration set at the **task** level will override the [**session**](#session)-wide communication configuration. For example, if the chat functionality is not set for the overall session but is enabled for a certain task, participants can use the chat feature for that task but not for the other tasks. You may also set different communication methods for different tasks to vary the communication methods across tasks.

The system supports four types of communication:

![task communication](images/taskCommunication.png)

- **No Chat**: Communication among participants is *not* allowed. Participants will not be able to see the **Group chat** panel on the main task page.
- **Group Chat Channel - No Constraint**: The **Group chat** panel will enable participants to send messages to everyone (broadcast) in the current task.
- **Matrix Chat - Constraint: matrix**: The **Group chat** widget will allow participants to only communicate with specific teammates. The permission to communicate with whom is defined using **Communication matrix constraint** during the [**session**](#session) configuration step. 
- **Dyadic Communication - Constraint telephone system**: If selected, only a single one-on-one chat at a time (exclusive dyadic communication) is allowed like a telephone call. For example, in a group of four subjects (A, B, C, D), while A and B are chatting, they will not be able to chat with anyone else. In the meantime, C and D are allowed to talk to each other. To initiate a dyadic chat, A should send a chat request to B. When B approves, their private message panel opens up, allowing them to exchange messages. Once one of them clicks the **Close communication** button, the chat ends on both sides, similar to a phone call.

	#### Chat script
The system can also send messages automatically posing as a bot, following a script. You will have to have a script created and ready using **Chat Scripts** under the **Admin** dropdown menu. You can then add the script to the **Chat script** field in the current task. 

> *IMPORTANT*: If the task is set as a **Solo Task**, the **Group chat** panel will not be shown, thus not allowing any communication. We recommend you set the communication configuration to **No Chat** to avoid confusion.

### Collaboration

The collaboration configurations enable widgets that support collaboration among group members. 

![](images/taskCollaboration.png)

- **Collaboration Todo List Enabled**: Checking this enables the participants to create items for a to-do list, which can be assigned to other group members, self-assigned, or unassigned. Participants can also mark or unmark as done. 
- **Collaboration Voting Poll Widget Enabled**: Checking this enables the participants to create a voting poll with different decision options, which members can vote. Each participant can select only one option for each poll.
- **Collaboration Feedback Widget Enabled**: Checking this enables an animated graph bar (sum to 100%) that displays each member's quantitative contribution to the task, which gets updated nearly real-time. 


### Research Group

You will now select the research groups to whom the current task will be available. 

![](images/taskResearchGroup.png)

Under **Available groups**, click on the name of the **research group** that should have permission to the current task. Then, check if the selected group has been moved to the right box under **Chosen groups**. You can undo this action by clicking on the name of the research group again. 

> *IMPORTANT*: Be sure to add at least one **research group** to which you belong. Otherwise, you will not be able to access the current task. 

## 7. Assign Tasks to a Task Group <a id="taskGroup"></a>
To use tasks in a session, you must group and assign them to a specific **task group**. When you [create a session](#session), you will be required to add task group(s) to the session. The term **task group** is a bit of a misnomer as you may add a single task or multiple tasks to a task group; however, you MUST create a task group as you can only add task groups, not tasks, to the session. 

To create a new task group, go to **Task groups** on the top menu and then click **Create new Task Group** on the upper right corner. To edit an existing task group, click the task group's name under **Task Group Name**. Either way, you will see the edit page that looks like this. 

![](images/taskGroup.png)

- **Task Group Name**: Add a name (ideally, a meaningful and intuitive one) for the task group. This name will appear in the configuration step when you [create a session](#session).
- **Add task to task group**: Select a task from the dropdown list and then click this button. You will see the selected task now added to the task group.
- Clicking the **trash icon** that appears next to the selected task removes the task from the task group. 
- You may drag and drop tasks to **change the order of tasks**. The number before the task name indicates when the task appears relative to other tasks.
- Make sure that the **research group** who owns this task group is selected in the right box under **Chosen groups**.
- Click **Create task group** to save changes. 


## 8. Create a Session <a id="session"></a>

With all the previous steps, you should be able to create a new session for your study. Remember that you can always reuse tasks and task groups you previously created. To create or edit a sesion you must first go into the study page under which you would like to create the session. And then click on the session name or the **Create new session** button.

The session page has many configuration fields as the following:

### Basic configuration

![](images/sessionBasic.png)

- **Session schedule type** - is how the session should start. There are two options available:
    - **Scheduled to a specific date** - if this is set the session will only allow subjects to join when the session is about to start. It uses the **Session start date** as the date/time the session should start.
    - **Perpetual for a period of time** - if this is set, the session will automatically start as soon as the right ammount of subjects (field **Number of subjects to start session**) is reached. Since the subjects won't be created beforehand, the system will use the **Subject prefix** field to discover that the current subject belongs to this session. This should be a sequence of letters and numbers without empty spaces. The session will accept subjects in the period between the **Perpetual start date** and **Perpetual end date** dates. 
![](images/sessionPerpetual.png)
- **Suffix** - here the study session prefix is already filled in, the suffix should probably be a number or a sequence of letters to better identify the session afterwards. 

### Pages
Similar to the tasks, the session also have some pages, they are described in the session page flow [section](#sessionPageFlow)

- **Intro page enabled** - if set the intro page will be displayed
- **Roster page enabled** - if set the team roster page will be displayed.
- **Waiting room time** - this field is not currently used (deprecated)
- **Display name change page enabled** - if set the subject will be able to change his display name to one that he types, instead of the one given by the researcher.
- **Done page enabled** - if set a done page will be displayed. This is the page where the final scoreboard table will be displayed as well if set to be displayed.
### Task execution
The tasks can be executed in three different ways:
- **Sequential, fixed order** - as the name suggests the system will use the order defined in the task grop as a "play list" and will do that sequentially.
- **Sequential, randomized order** - the system will randomize the order of the tasks from the task group, and the tasks will be executed sequentially.
- **Parallel** - the system will allow subject to change between tasks as they please. The time for all tasks to be completed will be defined by the **fixed iteraction time** field.

### Communication & collaboration
The communication and collaboration tools are identical to the task defined ones. Currently this is not working, but the ideia is to have a session wide definition or override that can be either enforced or be the default one if the tasks does not set any configuration for them.

### Feedback
- **Scoreboard enabled** - if set a scoreboard will appear at the done page. 
- **Scoreboard display type** - Ideally in the future we will support the display type to also happen at the end of each task.
- **Use display names** - if set the system will show in the scoreboard the display names (potentially given by the subjects at the diplay change page)
 
### Team composition
The session teams can be composed by different methods and at different moments.

- **Team creation method** - is how the system should creat the teams, the available options are:
    - **Specified by researcher** - the researcher will create the teams before hand (currently not supported)
    - **Randomly selected** - the system randomize the teams of size defined by the **Team size** field.
    - **Randomly selected - based on a matrix** - the system will use the provided **Team creation matrix** to create the teams according to the configuration.
- **Could not assign to team message** - this message will be displayed if the system can not add a subject to a team because the teams were already filled.

![](images/sessionTeam.png)
### Task groups
This is where the task groups get associated with the session. You can add more then one task group. The system will only display tasks groups that are associated with the research groups that you belong to.

![](images/sessionTaskGroups.png)

### Subjects
After saving a session, or clicking on one already created the researcher will be directed to a page similar to this:

![](images/sessionDisplayPage.png)

This pages provides the researcher the ability to setup the subjects by clicking in the **Edit subjects** button.

The following fields will be used if any of the tasks uses the *Matrix chat constraint* communication type.

It also allows the resercher to change the current communication matrix constraint by clicking in the **Edit communication constraint**.

#### Edit subjects
This page allows the researcher to do the following:

 - **Add subject** button: add a new subject to the subject list
     - **Subject external id** - is the id the subject will use in order to participate in the study. This can't be changed by the subject. Normally set to letters and numbers without whitespaces.
     - **Subject display name** - is the display name the system will use to identify the subject on the rosters and widgets. This can be overriden by the user if the *Enable display name page* is set to true.
 - **Add attribute** button: adds a new attribute to the subject. This attributes will be displayed when a subject mouses over the team roster. This is to be used to inform other subjects about specific skills or education the subject may have.
     - **Attribute name** - is the attribute name Ex.: *Education level*
     - **Attribute value** - is the the value itself Ex.: *Bachelor in computer science*
 - **The trash icon** will delete the current subject or attribute.

![](images/sessionEditSubject.png)
 
#### Edit communication constraint

This page enables the researcher to check which communication will be allowed between the subjects.
If set to true the communication will be allowed, if set to false it won't.

![](images/subjectCommMatrix.png)

#### Create channel

This page enables the researcher to crate/edit channels similar to group chats that only the selected subjects can view and send messages.

- **Channel name** - the name that will be displayed to the subjects chat under the team roster. This should not be a big name.
- **Subjects** - This panel allows the researcher to select the subjects that should be allowed to talk in this channel


![](images/channelSubjectDisplay.png)

## 9. Run a Live Session <a id="runLiveSession"></a>


