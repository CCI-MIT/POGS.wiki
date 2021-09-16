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

This document aims to give a broad [overview of POGS](#systemOverview) and provide a basic [tutorial](#tutorial) for users on how to create a study from beginning to end. Throughout the manual, **user** refers to a researcher who uses this system for administering online lab experiments for their research studies (we use **researchers** and **users** interchangeably). We use **subjects** or **participants** to refer to individuals invited to participate in a study run on POGS.

# System Overview <a id="systemOverview"></a>

POGS provides a general and flexible framework for conducting online experiments involving synchronous collaboration on a set of tasks by a group of humans and non-human agents. The software contains functionality to configure, schedule, run, and monitor sessions, and analyze task performance results. Participants can complete multiple tasks sequentially or simultaneously, depending on the configuration chosen by the researcher. The system supports various task types, including collaborative typing similar to Google Doc, multi-player games (e.g., sudoku, whac-a-mole, coordination games), multiple-choice tests, and survey. The software also provides several communication and collaboration tools, such as a text chat functionality, a to-do list, and a voting tool, which can be configured by the researcher for all or some of the tasks. POGS is designed to support sophisticated research designs that involve the collection of both individual-level and group-level data. For example, a researcher can administer a pre-test questionnaire (completed by individual group members independently), a series of collaborative tasks of various types (completed by a group working together), and a post-test questionnaire (completed by individuals independently) within a single platform without routing participants to different sites and platforms. 

Participants can join a session hosted on POGS from anywhere as long as they have reliable internet connectivity. Participants who sign up for a study usually receive a unique URL to a session, which starts when a set number of invited participants have logged in to the system. We recommend using the most updated version of **Chrome** as their browser to access the session. Once a session starts, participants are automatically led to complete the scheduled, timed tasks. Input from all group members are synchronized through the progression of the tasks and visible to all members.  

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


## 1. Create a Research Group <a id="createResearchGroup"></a>

The first step after login is to create a research group. A research group is a collection of users and it would typically consist of particular lab members who are involved in data collection. A single or multiple research groups can be linked to objects on POGS (e.g., task, task group, session).

To create a new research group click **Admin** and then **Research groups** (as shown in the screenshot below). Then, click **Create New Research Group**. Enter a group name and hit **Create Research Group**.

![Admin menu](images/adminMenu2.png)

If you would like to join an existing research group, you can [add yourself to that research group](#assignResearchGroup) or others who will run the study, as described in the next section.

## 2. Assign Users to the Research Group <a id="assignResearchGroup"></a>

To add a particular user to an existing research group, go to **Admin** and then click on **Users**. Select the user's first name, last name, or email address. It will open the **Edit user** page. On this page, under **Research groups**, make sure that the research group to which you want to add the user has been selected in the right box under **Chosen groups**. Simply clicking on the name of the research group will move the research group to the right box. You can undo this action by clicking on the name of the research group again. After finishing editing, click **Save user**.

![research group](images/researchGroup.png)


## 3. Create a Study <a id="createStudy"></a>

In POGS, a study simply refers to a collection of sessions. Researchers can create a study to group all the sessions of the research project. In some cases, researchers may create a study for sessions related to one of the experimental conditions and then a separate study for another condition, if applicable. This decision is up to the researcher. Note that different features of study conditions can be configured at various levels such as [task plugins](#taskPluginConfig), [tasks](#task), or [sessions](#session). For example, if you would like to vary the availability of communication channels across different sessions, you can enable a communication channel (e.g., text chat) in one session and disable it in another session. If you would like to vary that across tasks within the same session, you can turn on or off the chat functionality for certain tasks. More on this later.   

Each study is associated with a research group whose members have the permission to edit settings for the study and access its data. 

To create a new study, go to **Studies** on the top menu and click **Create new study**. To edit an existing study, click the study's name under **Study name** and click **Edit study**.

![session edit](images/sessionEdit.png)

The **Edit study** page has the following fields:

- **Study name**: A short title of the study. This title is shown on the admin menu page under **Studies** and is not visible to the study participants. 
- **Description**: A more detailed description of the study.
- **Session prefix**: This is a prefix that will be applied to all sessions associated with the current study. The prefix can contain letters and/or numbers without spaces or special characters.
- **Research groups** - Members of the research groups selected in the **Chosen groups** have permission to see and edit the study. 

> *IMPORTANT*: Make sure to include at least one of the research groups you or other users of your team are associated with; otherwise, you will not be able to come back and edit this study after saving and exiting the page. 

To save the changes, click **Save study**. Or hit **Cancel** to undo any unsaved changes.

## 4. Set Task Plugin Configurations<a id="taskPluginConfig"></a>

After creating a study, you need to set up tasks for the study. Every task in POGS is associated with a specific task plugin, and **you must create a task plugin first before making a task**. The system will not allow you to save the task without setting a proper task plugin. Task plugins provide ways to customize the tasks you want to use in your study. Each task must use one of the pre-made task plugins, but if you want to build your own task plugin, you can do so following the [developer manual for task plugins](https://github.com/CCI-MIT/POGS/wiki/Working-with-Plugins). All the task plugins can be seen by clicking **Admin** on the top menu bar and then **Task plugins**.

![Admin menu](images/adminMenu2.png)

Once you click on **Task plugins**, you will see a list of currently available task plugins. Refer to the [section on the types of task plugins](#taskPluginTypes) for the detailed descriptions of various task plugins. We recommend you check these descriptions before you decide on specific configurations for your tasks. 

Under **Task plugins**, you may create specific configurations that share the general characteristics of the chosen task plugin. When you try to create a new configuration or edit an existing configuration, you will see a page like this.

![survey plugin](images/surveyPlugin.png)

> *IMPORTANT*: In general, we recommend creating a **new configuration** for your task so you can avoid editing the existing configurations others might be using (not an issue if your team is the only user that has access to your POGS server). Before creating a new configuration, you may want to check the settings for an existing configuration similar to your task. If you decide that it is fine to use an existing configuration as-is for your research, you may not need to create a new configuration. In this case, simply remember the configuration name and add it to your task. See the [task section](#task) for more details.

To create a new configuration, first, enter a short, descriptive **Configuration name** and have the name noted. You will need this name when you create a task. 

Checking the box for **Use override scripts** will open options to add three types of **executable scripts**: **Script to run before work**, **Script to run after work**, and **Script to score**. Instructions on creating and using these scripts can be found in the [developer manual for executable scripts](https://github.com/CCI-MIT/POGS/wiki/Working-with-Executable-Scripts). Briefly, a **Script to run before work** allows you to incorporate information available at runtime into subsequent tasks (e.g., using on the roster of users, have a task that forces turn-taking among the users); a **Script to run after work** allows you to incorporate information available after task execution into subsequent tasks (e.g., displaying subject attributes such as gender and education gathered from an earlier survey task during subsequent tasks); and a **Script to score** allows you to use algorithms to score task performance during a live session (vs. after session).

**Dictionary** can be specified if you want to use a dictionary (a set of keys and values) to score task performance.

We will now briefly describe several built-in **task plugins** and how to use them. 

## 5. Learn the Types of Existing Task Plugins<a id="taskPluginTypes"></a>

### 5-1. General Typing (typingEtherpadPlugin)
***typingEtherpadPlugin*** allows a group of participants to type simultaneously, similar to Google Docs. It can be used for tasks that involve collaborative typing, writing, and brainstorming. 



### 5.2 Equation Typing (equationTypingPlugin)

***equationTypingPlugin*** is designed to support a brainstorming equation task in which participants have to type equations according to specific rules (e.g., an equation that sums to 10 using a set of digits). 

Here's what participants see in a live session:
![equation typing subject view](images/equationIndependent.png)

There are two execution modes in this plugin: **independent** and **interdependent**. The interdependent mode imposes a turn-taking rule among participants (one entry by one participant at a time and the turn is randomly assigned). In contrast, the independent mode does not impose any restrictions, allowing participants to type an entry at any time.


### 5.3 General Survey (surveyPlugin)

***surveyPlugin*** supports a questionnaire task. Six types of questions can be created using this plugin.
 
* **Introduction**: To add a brief text to a question
* **Short answer**: To ask a short open-ended question 
* **Multiple choice**: To ask a closed-ended multiple choice question
* **Select**: It is similar to the multiple-choice type, but choices are presented in a dropdown form.
* **Checkbox**: To ask a question where multiple options can be checked
* **Radio table**: To present a table of columns (e.g., answer choices) and rows (e.g., a set of questions). It is typically used to present survey scales.  

Also, you can insert variables to pipe the current session's subject names and task names. 

Currently, there are six variables: 

* **${allTeammates}**: To render display names of all teammates
* **${otherTeammates}**: To render display names of all but oneself
* **${lastTaskName}**: To render the name of the last task
* **${allTasksNames}**: To render names of all tasks in the session
* **${otherTasksNames}**: To render names of all other tasks besides the current task
* **${sessionName}**: To render the session suffix.

Here's an example where a researcher uses **${otherTeammates}** to use a network-type question:

![survey variables](images/surveyPlugin_var.png)

In a live session, names of all the group members except for the current user herself will be displayed in separate rows.

### 5.4 Qualtrics Survey Embedding (qualtrixPlugin)
Using ***qualtrixPlugin***, you can embed a survey made in Qualtrics into a task created in POGS. Note that every task in POGS is timed, and we recommend allowing sufficient time to complete the survey.
 
![qualtrics](images/qualtrics.png)

### 5.5 Memory Game (memoryGridPlugin)

***memorGridPlugin*** is used to support a game where participants see words randomly popping in an empty grid for a few seconds and disappearing and then, on the next screen, get asked to place the words they saw into the correct cell of the grid.

For example, participants see an animation like this,

![memory primer](images/memoryGridMoving.gif)

and then fill the grid on the next page.

![memory task](images/memoryGridMain.png)


### 5.6 Sudoku (sudokuPlugin)

**sudokuPlugin** is used to auto-generate a sudoku puzzle. Alternatively, researchers can create their own sudoku puzzles by entering numbers using this plugin. To let the system auto-generate a sudoku puzzle, select the difficulty (easy, medium, hard, or very hard) and hit **Create**. Positive numbers in the cells indicate the numbers that will appear filled or read-only in the actual task during live sessions. For the cells that will appear to be empty or to be filled by participants, enter numbers (answer keys) in negative. 

For example, the configuration below 

 ![sudoku setting](images/sudokuCreate.png)
 
will result in the sudoku puzzle that looks like the following in a live session. 
 
 ![sudoku live](images/sudokuLive_whole.png)
 
### 5.7 Whack-A-Mole Game (wackamolePlugin)
***wackamolePlugin*** generates a multiplayer whack-a-mole game. In the configuration setting, you may set the number of rounds, the length of time during which a mole is visible to subjects, the max number of moles at a time, and click delay. 

 ![whack a mole live](images/wackamoleLive.png)

### 5.8 Minimum Effort Game (minimumEffortPlugin)
***minimumEffortPlugin*** supports the minimum effort game, a coordination game where players simultaneously choose a number representing their effort. Each player's payoff depends on their effort level and the smallest effort selected by the group. 

Participants are given a table that describes the payoff rules and then options (numbers 1-7) to choose. After making a choice, they learn how much they earned from the previous round.

 ![minimum effort live](images/minimumeffortInstructions2.png)

### IMPORTANT: Please do NOT use the following plugins until further notice. 
* Specialized Typing (typingInColorsPlugin)
* Specialized Survey (surveyTwoAnswersPlugin)

## 6. Create Tasks <a id="task"></a>
After deciding which **task plugins** to use for your tasks and setting specific configurations, you need to create **tasks**. 

Under **Tasks**, click **Create new Task**. You will see the **Edit task** page. This page consists of multiple sections: basic, pages (intro, primer, interaction), communication, collaboration, and research groups. We will go through each of these sections below. 


### Basic

- **Task Name**: Add a descriptive task name. This name is used in the data files.
- **Task Plugin Type**: Add the task plugin type you will be using for this task (e.g., surveyPlugin)
- **Task Plugin Configuration**: Add the name of the task plugin configuration you created in the previous step. The dropdown list will be filtered after selecting the task plugin type to only show the configurations that belong to the chosen task plugin type.
- **Solo Task**: Checking this option will make the current task executed in a solo mode (i.e., an individual member works independently). All members of the current session will perform the task at the same time but they will not be able to see other members' work. Each participant's work will be saved separately.
- **Should Score**: Checking this option will run a task scoring algorithm after task completion. Setting the algorithm must be done during the [task plugin configuration step](#taskPluginConfig).

![Admin menu](images/editTaskBasic.png)

### Pages
A researcher can use up to three browser pages in sequence to construct a **task**: **Intro**, **Primer**, and **Interaction**. 

- **Intro**: It is an optional page typically used to display instructions before the actual task.
	- **Intro Page Enabled**: Check this box to enable the **Intro** page.
    - **Intro Text**: Add content of the **Intro** page.
    - **Intro Time**: Add duration of the **Intro** page in seconds. 


- **Primer**: It is an optional page tpically used to display task instructions or task stimuli. If both **Intro** and **Primer** are enabled, **Primer** follows **Intro**. Tasks using ***memoryGridPlugin*** use a **Primer** page to display the grid of words to be recalled. **Primer** is also useful for breaking up long instructions into two sequential screens (e.g., the first part in **Intro** and the second part in **Primer**)
   - **Primer Enabled**: Check this box to enable the **Primer** page. 
    - **Primer Text**: Add content of the **Primer** page.
    - **Primer Time**: Add duration of the **Primer** page in seconds. 
    - **Primer Video Should Autoplay Muted**: Check this box if there is a Youtube video embedded in the **Primer** page, and you want it to be auto-played in sync at page load. The autoplay only works if the sound is muted due to restrictions on Youtube. 

- **Interaction**: The **interaction** page is mandatory. It is where the **task plugin** will run and where the actual **task** will be executed.
    - **Interaction Time**: Add duration of the **Interaction** page page in seconds. 
    - **Interaction Widget Enabled**: If checked, you can add some content (e.g., a reminder of the task instructions) in **Interaction Text**, which will be displayed on the left side panel of the main task work page (see a screenshot below).

 
![task interaction live](images/taskInteractionLive.png)

### Communication
The communication configuration can be set to allow users to communicate with their teammates during the current task. If the communication feature is enabled, in a live session, the main task work page features a chat window on the right-side panel (see the image above and notice the "**Group chat**" box).

The configuration set at the **task** level will override the [**session**](#session)-wide communication configuration. For example, if the chat functionality is not set for the overall session but is enabled for a certain task, participants can use the chat feature for that task but not for the other tasks. You may also set different communication methods for different tasks to vary the communication methods across tasks.

The system supports five types of communication:

![task communication](images/taskCommunication.png)

- **No Chat**: Communication among participants is *not* allowed. Participants will not be able to see the **Group chat** panel on the main task page.
- **Group Chat Channel - No Constraint**: The **Group chat** panel will enable participants to send messages to everyone (broadcast) in the current task.
- **Matrix Chat - Constraint: matrix**: The **Group chat** widget will allow participants to only communicate with specific teammates. The permission to communicate with whom is defined using **Communication matrix constraint** during the [**session**](#session) configuration step. 
- **Dyadic Communication - Constraint telephone system**: If selected, only a single one-on-one chat at a time (exclusive dyadic communication) is allowed like a telephone call. For example, in a group of four subjects (A, B, C, D), while A and B are chatting, they will not be able to chat with anyone else. In the meantime, C and D are allowed to talk to each other. To initiate a dyadic chat, A should send a chat request to B. When B approves, their private message panel opens up, allowing them to exchange messages. Once one of them clicks **Close communication**, the chat ends on both sides, similar to a phone call.
- **Video Group Chat Channel**: This function is supported by the open source video platform [Jitsi](https://jitsi.org/), which works similarly to Zoom. If enabled, instead of the global chat panel, participants will see the video conference panel where each participant is stacked on top of each other. The basic setup with Jitsi's free servers does not allow recordings, but a paid subscription does.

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

Under **Available groups**, click on the name of the **research group** that should have permission to the current task. Then, check if the selected group has been moved to the right-side box under **Chosen groups**. You can undo this action by clicking on the name of the research group again. 

> *IMPORTANT*: Be sure to add at least one **research group** to which you belong. Otherwise, you will not be able to access the current task. 

## 7. Assign Tasks to a Task Group <a id="taskGroup"></a>
To use tasks in a session, you must group them into a specific **task group**. When you [create a session](#session), you will be required to add task group(s) to the session. The term **task group** is a bit of a misnomer as you may add a single task or multiple tasks to a task group; however, you MUST create a task group as you can only add task groups, not individual tasks, to the session. 

To create a new task group, go to **Task groups** on the top menu and then click **Create new Task Group** on the upper right corner. To edit an existing task group, click the task group's name under **Task Group Name**. Either way, you will see the edit page that looks like this. 

![](images/taskGroup.png)

- **Task Group Name**: Add a name (ideally, a meaningful and intuitive one) for the task group. This name will appear in the configuration step when you [create a session](#session).
- **Add task to task group**: Select a task from the dropdown list and then click this button. You will see the selected task now added to the task group.
- Clicking the **trash icon** that appears next to the selected task removes the task from the task group. 
- You may drag and drop tasks to **change the order of tasks**. The number before the task name indicates when the task appears relative to other tasks.
- Make sure that the **research group** who owns this task group is selected in the right box under **Chosen groups**.
- Click **Create task group** to save changes. 


## 8. Create a Session <a id="session"></a>

With all the previous steps completed, you are now ready to create a new session for your study! Remember that you can always reuse tasks and task groups you previously created. That is, you do not have to create new tasks or task groups for new sessions. To create or edit a sesion, go to the study page to which the session should belong to. Then, click on the session name or the **Create new session** button.

The session page contains the following configuration fields. 

### Basic configuration

![](images/sessionBasic.png)

- **Session schedule type**: This setting allows you to configure how the session should start. There are three options available. 
    - **Scheduled to a specific date**: If this option is selected, the session will start at a specific date and time and participants cannot join the session once the start time has passed. If you decide to use this setting, make sure to set the **Session start date** as the date and time the session should start. Note all dates and times follow the U.S. Eastern Time zone.
    - **Perpetual for a period of time with landing page**: If this option is selected, the session will automatically start (a) as soon as the set number of participants have joined, using the number set in the **Number of subjects to start session** field or (b) based on conditions defined a script. See the [developer manual for executable scripts](https://github.com/CCI-MIT/POGS/wiki/Working-with-Executable-Scripts) for more information about scripts. The session will accept participants between the **Perpetual start date** and the **Perpetual end date**. ![](images/sessionPerpetualLanding.png)
    - **Perpetual for a period of time with subject prefix script**: If this option is selected, the system will use the **Subject prefix** field to determine that the current subject belongs to this session. The subject prefix must be a sequence of letters and numbers without empty spaces. 

### Pages
A session consists of several pages, which can be turned on or off, depending on the researcher's needs. 

- **Intro Page Enabled**: If checked, the system will display an intro page, which is typically used to greet participants and provide an introduction of the study and the POGS interface. The intro page is displayed prior to the actual tasks. 
- **Roster Page Enabled**: If checked, the roster of group members who will work together during the current session will be shown.
- **Waiting Room - Maximum Waiting Time (in seconds)**: You may set how long before the session starts participants can enter the waiting room. 
- **Display Name Change Page Enabled**: If checked, participants can change their display name, which replaces the default name created by the system or the researcher. 
- **Done Page Enabled**: If checked, participants will be shown a page indicating they have completed the session after finishing the last task. Checking the box will open a text field where you can enter the text that will be shown to the participants. Done Page is also where where the final scoreboard table will be displayed if is set to be displayed.
- **Done Redirect Url**: If Done Page is enabled and a URL is entered here, participants will be redirected to the URL after finishing the last task. It is typically used to give participants a post-test survey hosted on a third-party platform such as Qualtrics. 
- **Session to session done redirection**: In some cases, researchers may need to run multiple sessions with the same set of participants. Checking this box will ensure that participants get redirected to the subsequent session. 

### Tasks
Researchers can set how tasks are to be executed during the session in the following ways:

- **Sequential, fixed order**: If this option is selected, the system will use the order defined in the task grop setting and execute the tasks sequentially (one task at a time). 
- **Sequential, randomized order**: If this option is selected, the system will randomize the order of the tasks from the task group and execute the tasks sequentially (one task at a time).  
- **Sequential, randomized task group order**: If this option is selected, the system will randomize the order of the task groups (applicable when multiple task groups are used for a single session) and execute the tasks sequentially (one task at a time). That is, the order within each task group is fixed but the order of the task groups is randomized. 
- **Parallel**: If this option is selected, the system will execute all the tasks simulatenously and allow participants to move between tasks as needed. Once you select this option, a new field called **Fixed interaction time** opens up and the number (in seconds) entered here defines the length of time given to complete all the tasks.

### Communication & Collaboration
Communication settings and collaboration widgets are the same as the ones in the task settings. See the [task](#task) setting instructions. 

### Feedback
- **Scoreboard Enabled**: If checked, a scoreboard summarizing task performance scores will appear at the **Done Page**.
- **Scoreboard Display Type**: Currently, we only support displaying the scoreboard at the end of the session, but we plan to have a functionality of displaying it at the end of each task. 
- **Use Display Names**: If checked, the system will show the scores with participants' display names instead of the default system-generated names. 
 
### Team composition
A team can be composed in the following ways: 

- **Team Creation Method**: It defines how a team is to be composed once the set number of participants have joined the session. Currently, there are two options:
    - **Randomly selected - multiple groups of a single specific size**: If this option is selected, the system will randomly assign participants to teams of a particular size as defined by the number in the **Team size** field.
    - **Randomly selected - multiple groups of multiple sizes (based on a matrix)**: If this option is selected, the system will use the information entered in the **Team Creation Matrix** field to create teams. 
- **Could Not Assign to Team Message**: Text entered in this field will be displayed to participants if the system failed to assign them to a team (e.g., extra participants due to over-recruitment)

### Scripts
You can run scripts that define advanced settings for session execution. Scripts must be pre-written and saved using **Executable Scripts**. 

- **Session wide script override**: Select a script that defines settings applicable to the entire session can be used. 
- **Script that runs before the session start**: Select a script that defines settings prior to the session start (e.g., random assignment of participants with a certain condition) 
- **Script that runs after the session is done**: Select a script that defines settings after the session is completed (e.g., setting a particular way of displaying the scoreboard)

### Task groups
This is where you select the task groups to run for the given session. You can add more than one task group. The system will only display task groups that are associated with the research groups that you belong to. Clicking the task group names in the left box under **Available groups** will move them to the right box under **Chosen groups**. 

![](images/sessionTaskGroups.png)

Click **Create session** to save the session settings. 


### Subjects
Once you create a new session or click an existing session, you will be directed to a page where you can define settings for session participants and advanced communication settings among the participants. The page looks like this:

![](images/sessionDisplayPage.png)

#### Edit communication constraint

This setting is used if any of the tasks uses the *Matrix chat constraint* communication type.
This page enables the researcher to pre-define whether communication will be allowed between certain participants. If a small box is checked between a participant in a column and a participant in a row, communication between them will be allowed. 

![](images/subjectCommMatrix.png)


#### Create channel

This page enables the researcher to create sub-group channels within a group. That is, in addition to the global group chat where everyone can talk with everyone else, sub-group channels can be created to offer a separate communicaiton channel to a subset of participants. 

- **Channel name**: Enter a name that will be displayed to the participants under the team roster. Choose a short name. 
- **Subjects**: Select the subjects that should belong to the channel created above.  

![](images/channelSubjectDisplay.png)



