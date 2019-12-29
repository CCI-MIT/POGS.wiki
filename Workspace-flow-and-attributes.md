# Workspace flow and attributes
The POGS system follows a session and page flow as described in [[POGS-User-Manual]].
The purpose of this document is to guide how this flow is achieved under the hood, the flow and the attributes.

#Workspace flow
## The session lifecycle:


1. **Initial state** - before any scheduling is done
2. **Scheduled state** - the session has a date to start and is waiting until that time comes, or if all subjects that were set to participate check in.
3. **Configuring state** - the session is about to start and is being configured subjects can begin to check in.
4. **Running state**  - the session is running and the subjects are interacting.
5. **Final state** - the session has gathered all data from its execution, the scoring is done and all data is ready to be exported or replayed.


The system's `SessionCron.java` constantly checks for sessions that should be starting on 5 minutes prior to session start, or
perpetual sessions that haven't yet being started.

Changing them from state 2(Scheduled) to 3(Running) state.

For each session that needs to start, the system opens a new Thread implemented by `SessionRunner.java` to handle all things related to that session. From task scheduling and team handling.

From this stage on the `SessionRunner.java` will hold all data related to the session. The flow inside this file is described next.

The sessions can be either perpertual or scheduled, for each case we have different flows:

### Perpetual sessions.

For perpetual sessions the system does not need to create several things, since this is a skelethon session, when the trigger is reached
a new session will spawn from the original perpetual session, and this new session will be a scheduled one.

The only purpose of the perpetual session is to save all checked-in subjects either by external_id or by landing page.
With the list of subjects the system performs checks against the conditions for a new session to start, there are two types of conditions:

- Number of checked in subjects
- Condition script.

The condition script will be explained at [[Working with Executable Scripts]], but the basic idea is that this script
will tell the system if it needs to start a session, and the selected subjects that will be joining this session.


In both cases if the condition is met and the system has a green light to start a new session the following steps will be taken:
- Remove the selected subjects from the checked in list.
- Create a new (Scheduled) session copying all configurations from the perpetual session.
- Move all subjects to the new session. They were previously associated with the perpetual session's id.
- Move all subjects attributes and communications as well.
- Automatically check-in all users in the new session.

The new created session will then be a scheduled one, and its flow will be the same as a regular scheduled session.
The selected subjects will be forwarded to the new session's url automatically. 

### Scheduled Session
Since the start time is known, the system can perform initializations before subjects have checked in.
This initialization will do several things:
- Configure the session with its state in the database. (change the session statys to configured)
- Setup all rounds (This is currently set to be only one round). This is a legacy functionality, that is no longer used.
- Setup the list of tasks that will be executed.
- setup the subject list from the database.


Now the Thread will wait until the session is ready to start.

**All the expected subjects have logged in, and the time is right.**

If the session is ready to start the system starts the session:
- Runs the before session starts script. See [[Working with Executable Scripts]]
- Updates the session status to be in the Running state in the database.
- Configures this new round.


The system supports two running modes:

- Sequential - Tasks will be executed one after another, following a playlist. The subject can't chose the current task.
- Parallel - Tasks can be executed in parallel, the subject can choose the one he/she wants to work on.

#### Round configuration for sequential mode
The sequential mode is enforced using a schedule.
- The system creates the schedule for all the pages in the workspace flow.
- It also schedules all new threads related to task execution:
   - Before task scripts
   - After task scripts
   - Chat scripts
   - Scoring Scripts
- Creates the teams 
- Creates the completed tasks. [See te attributes section](#attributes)
#### Round configuration for parallel mode
- Syncronize all tasks with beginning and end times exactly the same.
- It also schedules all new threads related to task execution, but to the same time:
   - Before task scripts
   - After task scripts
   - Chat scripts
   - Scoring Scripts
- Creates the teams 
- Creates the completed tasks. [See te attributes section](#attributes)

All users now are forwaded to the first task in the task list. EVEN if the session is running in parallel mode.

From this poing on the regular flow is followed for sequential sessions.
This is done using a ping system. That constantly checks for the current URL and the time to change to the next URL.
The `SessionCron.java` handles the broadcast message creation `sendSessionFlowBroadCastMessages`, that gets sent to ALL subjects.


#Attributes <a id="attributes"></a>

To allow maximum flexibility the system adopted the idea of having attributes to configurations and persisted session data.

The system handles all attributes in the basic structure:
 - Attribute name
 - Attribute value:
    - String
    - Integer 
    - double value
 - Extra information
 
 These are the attributes the system has:
  - Task execution attributes - Where all attributes related to the task plugin configuration are saved.
  - Session execution attributes - Where attributes related to session execution can be  saved.
  - Completed task attributes - Where all completed task attributes are saved.
  - Subject attributes -  Where all subject attributes are stored.
  
 
 Prior to session start. The system creates new completed task entries. 
 For each  task the system checks if the task should run on solo or team mode.
 And creates the completed task entry according to that configuration, if set in team mode,
 the system loops all teams and creates one entry for each team. If solo mode, the system creates a new completed task for each subject.
 
 Think of the completed task as the Test sheet that will in the future hold all answers.
 
 The answers are actually saved in the Completed Task Attributes.
 
 The system also uses a data structure to save events marked to be saved in the database. The `EventLog.java`
 This events can be replayed because they hold the exact same data that was broadcast during the session execution.
 But is up to the developer to implement a logic that can handle the replay.
 If a subject refresh his browser the expected behavior is to have the same result that the other subjects have.
 
 This is the complete list of all data and attributes used for the task flow:
 
 Entity name         | Structure          | Scope            | Description     |
 --------------------|------------------|----------|------------------|
 TaskExecutionAttribute | Basic attribute  | Task configuration and execution |Holds all of the configuration data for the plugins. The developers can create as many as they want, and with the string field being a TEXT field in the database they can use JSON to hold complex data structures.|
 Dictionary DictionaryEntry | Custom structure  | Task configuration and execution | This is helper entity for large amounts of data, to be used for task plugins that either need to load data in increments instead of the whole data batch at once, and also to help with scoring text related entres that have categories.|
 CompletedTaskAttribute | Basic attribute  | Task execution Data export | Holds all subject created entries. Can be either direct user entry like a sudoku answer or a mouse movement.|
 CompletedTaskScore | Custom  | Task execution Data export | Saves information related to the task score. Even extra information like unprocessed strings could be saved in this attribute.|
 EventLog | Custom  | Task execution Data export | Saves all events that the developer marked to be saved. This can be replayed as they save the timestamps and all data sent. All chat communication is saved using this attribute|
 SessionExecutionAttribute | Basic attribute  | Session execution| Saves data related to the session execution like specific combinations chosen by a trigger script .|
 TodoEntry | Custom| Task execution (feedback) | Allows subjects to create  todo entries that can be marked as done, this is saved using completed task id as reference.|
 VotingPoll (typo in db and code) | Custom| Task execution (feedback) | Allows subjects to create voting polls, this is saved using completed task id as reference.|
 
 