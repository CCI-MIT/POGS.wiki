# POGS User Manual
This is the user manual for the Platform for Online Group Studies (POGS). The purpose of this document is to give a broad overview of the system inner works, and provide a basic tutorial on how to create a study from beginning to end. Here **user** refers to researchers who use this system for administering online lab sessions for their research studies (we will use **researchers** and **users** interchangeably). We will use **subjects** or **participants** to refer to individuals who are invited to these sessions to participate in the research.

## System Overview
The POGS system provides a general and flexible framework for conducting online experiments involving real-time collaboration by human groups. The system is designed to help academic researchers administer a set of online tasks for groups of individuals who can interact and communicate with each other. The software contains functionality to configure, schedule, run, monitor, and analyze tasks and task performance results. Tasks can be completed sequentially or in parallel, depending on the configuration chosen by the resaercher. The software also provides a number of collaboration tools, such as a chat functionality, a to-do list, and a voting tool, which can be configured by the researcher for some or all of the tasks to be administered. 

The core software is written in Java using the Spring Framework for the backend and JavaScript for the browser frontend. 

From the participant’s point of view, each session starts when invited participants have logged in to the system. Participants can log in from different computers using Chrome, Safari, or Firefox. The system automatically leads the group through the scheduled tasks, collecting their answers, allowing the group to communicate, and ensuring that all members are synchronized through the progression of the tasks. Group members can simultaneously work on the same tasks while seeing other participants’ contributions live, similar to the features offered by Google Docs and video-conferencing software.

We will now describe how to conduct an online experimental study using POGS, which starts with creating a **study**.

### Study
**Study** is a collection of several **sessions**. In many cases, a **study** may include various conditions (e.g., control condition and experimental conditions) that are applied to the associated **sessions** either in the form of configuration changes (e.g., disable the **communication** functionality for a certain condition), or different subject groups (e.g., create conditions based on participant attributes which are collected a priori). 

The **study** is also attached to a **research group**. Only users associated with the same **research group**(s) will be able to see the **study** and **session** data, and access its configurations.

### Session
A **session** is a scheduled event, or a perpetual event, that uses a set of pre-configured settings that allow invited **subjects** to participate in performing a set of **tasks** in a predefined time period.

#### The _session_ has the following lifecycle:


1. **Initial state**: Before any scheduling is done
2. **Scheduled state**: A date and time to start the **session** is scheduled. The **session**  is set to start on the scheduled time or when all **subjects** that were set to participate check in.
3. **Running state**: The **session** is running and the **subjects** are participating in the tasks.
4. **Final state**: The **session** has gathered all data from its execution, the scoring is done, and all data is ready to be exported or replayed.


#### The session page flow<a id="sessionPageFlow"></a>

The **subjects** check in and if the **session** is set to start in at least 10 minutes they are redirected to the **waiting room** page; if not, they are shown a message that says they came to the **session** too early.

The **session** is composed of a sequence of pages that the **subjects** are automatically guided through.

This is the current session page flow:


Page number         | Page           | Description     |
--------------------|------------------|------------------|
1 | Check-in page   | This page asks the subject for the external ID the researchers sent to the subject before the session starts.   |
2 | Waiting room   | Subjects that have successfully checked in will wait for the scheduled start time or wait until the set number of subjecsts have checked in.   |
3 | Session intro page   | If enabled, this page will be displayed to all subjects before tasks. This is usually a good place to explain how the session will run and to give extra information such as the interface layout, communication capabilities, and how they are expected to work using the system.   |
4 | Diplay name   | If enabled, it allows the subjects to change their display names. By default, they will be set as equal to the external ID. Researchers can also set a new display name, different from the external ID.  
5 | Team roster   | If enabled, the system allows the subjects to see their team roster before the tasks begin.
6 ... n| Task states | The task states will be described in the next section.
n ... n+1| Done page | If enabled, the final page is displayed. Researchers can choose to show a thank you message, or post-session instructions. If scoring is enabled, the scoreboard will be displayed during this state.
n+1| Redirect | If enabled, the system redirects the user to an external site, determined by the researcher.

##Task
**Tasks** are the activities that the **subjects** will be asked to work on during the **session**. Typically a **task** is an exercise that can be done either in a group or solo mode. The actual **task** page is often preceded by extra pages where researchers can provide information about task requirements, as described in the following. 

### The task page flow <a id="taskPageFlow"></a>

Each **task** is to be presented through several pages sequentionally, through which the **subjects** are automatically guided. 

If the **session** is set to allow **tasks** to be run in parallel (i.e., tasks will be presented simultaneously instead of sequentially), the _tasks will only have the task work stage_.


Page number         | Page           | Description     |
--------------------|------------------|------------------|
1 | Task Intro   | If enabled (and if the task execution type under **Advanced - Tasks** is set to one of the sequential modes), the system displays an introduction page.   |
2 | Task Primer   | If enabled (and if the task execution type under **Advanced - Tasks** is set to one of the sequential modes),the system displays a primer page for information regarding the given task. A primer can be used for tasks that include a stimulus to be shown for a short period of time before the actual task (e.g., displaying content that needs to be memorized in the subsequent page) or when there is need for displaying additional information on a separate page following the task intro (e.g., displaying a practice question of logic puzzles).    |
3 | Task work   | This is the actual task work page that the subjects will work on with other group members.|



#Tutorial
This tutorial will guide users to create a working study with sessions. 

## Create Researh Group
The first step after [login](https://pogs.info/admin) is to create a **research group**. If you would like to join an existing **research group**, you can [assign that **research group** to you or other users](#assignResearchGroup) who will manage the study.

To create a new **research group** click **Admin** and then **Research groups**. Then, click **Create new Research Group**. Enter a group name and hit **Create Research Group**.

![Admin menu](images/adminMenu2.png)

## Assign Research Group to User <a id="assignResearchGroup"></a>
To assign a **research group** to a certain user, go to **Admin** and then **Users**. Select the user's first name, last name, or email address. It will open **Edit user** page. On this page, under **Research groups**, make sure that the **research group** the **user** should be part of is selected in the right box under **Chosen groups**. Clicking on the name of the **research group** will move the name to the right box. You can undo this action by clicking on the name of the **research group** again. After finishing editing, click **Save user**.

![Admin menu](images/researchGroup.png)


## Study
**Study** is a container of sessions. All the **studies** a user can see are listed [here](http://pogs.info/admin/studies).
Click **Create new study** to create a new **study**. To edit an existing **study**, click the name of the study under **Study name** and click **Edit study**.

The **Edit study** page has the following fields:

- Study name: A short description of the study, which will determine how it is going to be referred in the future.
- Description: A more detailed description of the study.
- Session prefix: This is a prefix that will be applied to all sessions under the given study. Usually contains letters and numbers without spaces or special characters.
- Research groups - This association will determine who has the permission to see and edit the study. **_Make sure to include at least one of the research groups you or other users of your team is associated with; otherwise you will not be able to edit this study after saving_**.

To save the changes, click **Save study**. Or hit **Cancel** to undo any unsaved changes.
![Admin menu](images/sessionEdit.png)

## Task Plugin Configuration<a id="taskPluginConfig"></a>
After setting a **study**, you may want to set up specific tasks that will be used for the **study**. All tasks in the POGS system have a **task plugin** associated with them. **Task plugins** provide ways to customize the **tasks** you want to use in your **study**. Each **task** must use one of the available **task plugins**, but if you want to build their own plugin, you can do so following the guide [here](https://github.com/CCI-MIT/POGS/wiki/Working-with-Plugins). All the **task plugins** can be seen by clicking **Admin** on the top menu bar and then **Task plugins** or [here](https://pogs.info/admin/taskplugins).

![Admin menu](images/adminMenu2.png)

There are several types of **task plugins**. See [the developer manual for task plugins] (https://github.com/CCI-MIT/POGS/wiki/Working-with-Plugins) for the detailed descriptions of various **task plugins** and how to develop them. Ideally you should have a list of tasks you want to run and have decided specific configurations for each task (according to your study design) prior to this step. When you try to edit a specific configuration, you will see this page.

![Admin menu](images/surveyPlugin.png)
All plugin configurations will be different, but all of them have the configuration name field as shown in the image above. Remember the name you gave to the configuration as it will be needed when you create a **task**. 

Checking the box for **Use override scripts** will open options to add three types of executable scripts: **Script to run before work**, **Script to run after work**, and **Script to score**. Details on how to create and use these scripts are described in [the developer manual for executable scripts](https://github.com/CCI-MIT/POGS/wiki/Working-with-Executable-Scripts). Briefly speaking, **script to run before work** allows you to incorporate information available at runtime in following tasks (e.g., based on the roster of users, have a task that forces turn taking among users); **script to run after work** allows you to incorporate information available after task execution in following tasks (e.g., adding subject attributes from an earlier survey task to future tasks); and **script to score** allows you to use algorithms to calculate task scores.

**Dictionary** can be specified if you want to use a specific dictionary (a set of keys and values) to score tasks. 

We will now briefly describe several built-in **task plugins** and how to use them. 

### Types of Task Plugins
* #### Sudoku
This plugin can generate a sudoku puzzle or you may enter numbers on your own to create your own sudoku puzzles. To create a new sudoku puzzle, under **Task Plugins**, click **sudokuPlugin**. Click **Create new configuration**. To let the system auto-generate a sudoku puzzle, select the level of difficulty (easy, medium, hard, or very hard) and hit **Create**. Positive numbers in the cells indicate the numbers that will appear filled or read-only in the actual task during live sessions. For the cells that will appear to be empty or to be filled by participants, enter numbers (answer keys) in negative. These numbers will not appear in the live session but will be used for scoring.

 ![Admin menu](images/sudokuCreate.png)

* #### Whack-A-Mole
This plugin can generate a multiplayer whack-a-mole game. To create a new game plugin, under **Task Plugins**, click **wackamolePlugin**. Click **Create new configuration**. You may set the number of rounds, the length of time during which a mole is visible to subjects, the max number of moles at a time, and click delay. 

* ####Typing
Allows subjects to type at the same time, similar to Google Docs.

* #### Typing with colors
Allows subjects to first pick the color they will use.

* #### Equation
Allow users to type equations that comply with the imposed rules, like not allowing or enforcing specific digits.

* #### Memory Grid
A memory game, that first shows the texts to be memorized and then allows users to input the answers in a grid

* #### Minimum effort
A minimum effort game

* #### Survey
A form like survey that can use some variables like the subjects names and tasks names

* #### Survey with two fields
Allows for one question to have to answer fields that require different subject's answers.


## Task
Creating a task can be divided in may areas:
### Basic configuration

- Task name - As the task should be refered to, this will be used in the data exporting
- Task plugin type - The plugin that is task will be using.
- Task plugin configuration - The configuration name created in the task plugin configuration step. The list will be filtered after selecting the task plugin type to show only the ones that belong to that task plugin.
- Solo task - This will make this task execution be in solo mode. All subjects will see the task but it won't be shared between them, each subject will have their results saved separatedly.
- Should score - This will run the task scoring algorithm after the task execution. The task plugin has the implementation logic for the scoring, and the data should be saved in the [task plugin configuration step](#taskPluginConfig)

![Admin menu](images/editTaskBasic.png)

### Pages
As discussed in the task page flow [section](#taskPageFlow), there are pages that the task can use:

- **Intro page enabled** - Intro is a page to display information to help the subjects in doing the task itself. Ex.: Please fill all the squares with the appropriate answer for the sudoku game.
    - **Intro time** is the ammount of seconds this page will be displayed, before redirecting the subject to another page. 
    - **Intro text** is the content to be displayed to the subjects.
- **Primer page enabled**- Primer is a page to display data related to the task. Memory tasks usually use this page to display images or words to be memorized. 
    - **Primer time** is the ammount of seconds this page will be displayed, before redirecting the subject to another page. 
    - **Primer text** is the content to be displayed to the subjects.
    - **Primer video should autoplay muted** this is only used if there is a video embeded in the primer's content, and the researcher wants it to be auto played in sync at page load, because of Youtube's restriction this can only work if the sound is muted.
- Interaction page - This page is mandatory, it is where the task plugin will run and where the task will be executed.
    - **Interaction time** is the ammount of seconds this task will allow users to work on before redirecting it to another task.
    - **Interaction widget enabled** if set to true will display the contents of the next field **Interaction text** on a left side panel, on the task work page.
    - **Interaction text** content to be displayed to the subjects.

![Task primer edit](images/taskPrimerEdit.png)

### Communication
The communication configuration can be set to allow users to use different communcation methods.

The four types of communication:

- **No chat** - No communication will be allowed.
- **Group chat channel - no constraint** - A group chat panel will enable users to send messages in broadcast to everyone in the same session he is in.
- **Matrix chat constraint** - the chat widget will allow subject that have permissions to communicate based on a communicatio matrix that will be defined in the session configuration section, this matrix defines not only the other subjects but also sub channels that the user may belong to, these channels behave just like the group chat.
- **Dyadic communication constraint.** This constraint will only allow billateral communication after a process of request chat - approval response is done. Subject ***A*** will send a chat request to subject ***B**. Subject ***B*** approves and then their private message panel allow them to exchange messages. Once one of the two click the **Close communication** button the chat ends on both sides, like a phone call would.
![](images/taskCommunication.png)

The system can also send messages automatically, following a script.
The **Chat script** field can be set to the desired script, which can be created at the **Chat script** item in the **Admin** menu.

Important disclaimers

Obs1:If the task is set to solo, any chat configuration wont allow any communication because the only subject on that task is the current solo subject. It is advised to set the communication to **No chat**

### Collaboration

The collaboration configurations can enable widgets that are handy helpers to organize and divide work among the subjects. These tools are only used by the subjects themselves, the researcher can only enable/disable them.

- **Todo list** - this enable the subjects to create todo items, that can be self assigned/unnassigned, marked/umarked as done.
- **Voting poll widget** - this enable the subjects to create voting polls with different options that the subjects can vote one. Each subject can select only one option for each poll.
- **Collaboration feedback widget** - this enables a graph bar (sum to 100%) to display each subject contribuition to the task at hand. This is a quantitative display of work between the subjects.

![](images/taskCollaboration.png)


###Research group
This panel allows the researcher to select the research groups this task will be available to.

![](images/taskResearchGroup.png)

**Beware that if you do not add at least one research group you belong to, the task will not be accessible to you.**

## Task group <a id="taskGroup"></a>
The task must be grouped together to be used in a session. 

This is done in the edit/create task group [page](http://baphomet2.mit.edu/admin/taskgroups/create).

- **Task group name** - is the name by which this group will be refered to. This name will appear on the session configuration screen.
- **Add task to task group** - this button adds (appends) the currently selected task to the task group.
- **Trash icon** - removes the selected task from the task group
- **Drag and dropping** - Tasks can be drag & dropped to change their order of execution. The number before the task name indicates the order of execution of each task.

You must either create/save the task group for the changes to be saved.

![](images/taskGroup.png)

## Session
With all the previous steps you should be able to create a new session for your study. Remember that you can always reuse tasks configurations, tasks, and task groups from previously created ones.
To create or edit a sesion you must first go into the study page in which you would like to create the session.And then click in the session name or in the **Create new session** button.

The session has many configuration fields they are divided as follows:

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
