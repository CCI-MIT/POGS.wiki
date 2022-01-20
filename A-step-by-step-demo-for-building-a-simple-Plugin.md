In this step-by-step demo, we are building a simple Tic Tac Toe POGS Plugin. This exercise is expected to expose you to all the necessary building blocks in the process of developing a POGS Plugin. We've divided this document into the 3 broad categories of code a developer would have to write and since these blocks are sequential we suggest that you cover these sections in order. 
Usually one would play Tic Tac Toe as a single player but, in order to demonstrate POGS' functionality, we are going to treat this as a multi-player game with two teams - Team-X and Team-O. These teams can have an arbitrary number of players and the developer can enable the researcher to configure this.

## Setting up the Task
One of the scripts that gets executed prior to the subjects participating in the Task is the taskBeforeWork.js (https://github.com/CCI-MIT/POGS/blob/master/src/main/resources/plugins/ticTacToePlugin/taskBeforeWork.js). This script does certain bookkeeping activities such as assigning players to teams, deciding who starts, etc.

In the following lines, we randomly assign the players to 2 teams and perform a coin toss to decide which team gets to start. It is worth noting that the `teammates` variable is injected into this script by the POGS framework. It is an array of objects that contain several attributes about the subjects participating in the task. We use the `externalId` attribute to keep track of which team they belong to.

`var teammatez = JSON.parse(teammates);`

`var teamX = [];`
`var teamO = [];`

`for(var i=0; i < teammatez.length; i++){`
    `if(i%2 ==0){`
        `teamX.push(teammatez[i].externalId);`
    `} else {`
        `teamO.push(teammatez[i].externalId);`
    `}`
`}`

`var shouldXStart = parseInt(Math.random() * 2) === 0 ;`

Once we have made these decisions, we need to communicate them to the other scripts. In order to do this, we create an array of key-value pairs - `attributesToAddz` and instantiate the `completedTaskAttributesToAdd` variable. The POGS framework ensures that the contents of the `completedTaskAttributesToAdd` variable are accessible across the Plugin scripts and in this way permits inter-script communication.

`attributesToAddz = [];`


`attributesToAddz.push({"attributeName": "teamX",`
    `"stringValue":JSON.stringify(teamX) })`

`attributesToAddz.push({"attributeName": "teamO",`
                          `"stringValue":JSON.stringify(teamO) })`

`attributesToAddz.push({"attributeName": "shouldXStart",`
                          `"stringValue": shouldXStart })`

`completedTaskAttributesToAdd = JSON.stringify(attributesToAddz);`

## The Task itself
In this section, we will talk about the script(s) and HTML files that the subjects would interact with. The two most important ones are: 
1. taskWork.html - https://github.com/CCI-MIT/POGS/blob/master/src/main/resources/plugins/ticTacToePlugin/taskWork.html 
2. taskWork.js - https://github.com/CCI-MIT/POGS/blob/master/src/main/resources/plugins/ticTacToePlugin/taskWork.js

### The HTML file
This file can be divided into 2 top-level <div> tags - 
1. The 'heading' tag to display the status of the game (https://github.com/CCI-MIT/POGS/blob/695caa6dd0861a827ef6ad25ed4df8ee46e7f3a3/src/main/resources/plugins/ticTacToePlugin/taskWork.html#L4): This section can exist in two states - (1) when the task is in progress it displays whose turn it is and (2) when the task is over, it displays the result of the task.
2. The 'tic-tac-toe' tag (https://github.com/CCI-MIT/POGS/blob/695caa6dd0861a827ef6ad25ed4df8ee46e7f3a3/src/main/resources/plugins/ticTacToePlugin/taskWork.html#L4): This section contains the actual grid with 'tic-tac-toe-cell' elements that get populated (with X or O depending on whose turn it is) when users click on them.


### The Javascript file
**Boilerplate Code** <br/>
Programming the task work for a POGS plugin usually begins with some boilerplate code such as the following. Here we create a plugin with the name `ticTacToePlugin` and register a call back function. In this example, this function creates an object of TicTacToeGame (see below for a description of this class) and calls its setupGrid method. The `this` operator in this call back function allows us to access completed task attributes that we had previously created. Depending upon the type of these attributes we call the suitable methods. For our example, all of these happen to be string attributes so, we use the `getCompletedTaskStringAttribute(...)` method to obtain the `teamX`, `teamO` and `shouldXStart` completed task attributes that we had created earlier (see "Setting up the Task"). 
Lastly, we ensure that whenever one of the clients broadcasts a task attribute, it is received by all the other clients and `broadcastReceived(...)` method on those clients is invoked. We describe this in greater detail in the following section.

`var ticTacToePlugin = pogs.createPlugin('ticTacToePlugin',function(){`


    `var ticTacToeGame = new TicTacToeGame(this);`
    `// get config attributes from task plugin`

    `ticTacToeGame.setupGrid(this.getStringAttribute("gridSize"),`
                            `JSON.parse(this.getCompletedTaskStringAttribute("teamX")),`
                            `JSON.parse(this.getCompletedTaskStringAttribute("teamO")),`
                            `this.getCompletedTaskStringAttribute("shouldXStart")=="true");`

    `this.subscribeTaskAttributeBroadcast(ticTacToeGame.broadcastReceived.bind(ticTacToeGame))`

`});`

**TicTacToeGame Class** <br/>
This class contains the logic that executes at the clients of all the subjects participating in the task. For better readability, we have broken the functionality into several helper methods. We go over the important methods in this section - the code in the methods that we don't describe here is easy to read and fairly self-explanatory.

1. `setupGrid(gridSize, teamX, teamO, shouldTeamXStart)` <br/>
This is the starting point for the program and the only method that is invoked by the boilerplate code described in the previous section. In this method we begin by (1) clearing the grid, (2) discovering who the members of teams X and O are, (3) discovering whose turn it is - we store this information in the **currentTeamsClass** attribute and in later methods this would be used to determine whether a click is 'legal' or not, (4) registering the `handleOnClick` method to be invoked when one of the HTML elements with the `tic-tac-toe-cell` class are clicked, (5) ensure the right portions of the 'heading' tag in the `taskWork.html` are visible.
2. `handleOnClick(event)` <br/>
In the `setupGrid(...)` method we register this method to be invoked whenever a subject clicks on a `tic-tac-toe-cell`. We begin by parsing the index of the cell. As a next step we check whether it is the turn for this subject's team or not - `this.currentTeamsClass != this.myTeam`. Finally, we check whether the cell in concern is already filled or not. If it isn't the subject's team's turn or if the cell is already filled, we abort the execution of this event and return. If the execution is not aborted we save this event as a completed task attribute and as a consequence, broadcast it to all the other clients. This broadcast will be processed by the `broadcastReceived(...)` method.
3. `handleHover(event)` <br/>
In this plugin we also broadcast to all the clients if a certain client is hovering over a cell or not. This is done in the `handleHover(...)` method.
4. `broadcastReceived(message)` <br/>
In this plugin we save two categories of completed task attributes - (1) when a subject hovers over a cell and (2) when a cell is filled by one of the subjects. POGS ensures that these attributes and their values are broadcast to the clients (including the client performing the action that triggers the broadcast in the first place) of all the participating subjects. For the first category (`attrName == "focusInCell"`) we simply colour the cell to indicate that one of the subjects is hovering over it. For the second category, we modify the HTML of the corresponding cell to indicate that one of the subjects filled it. Lastly, we also check if the game may be over. If the game is not over we switch to the other team's turn. If the game is over, we modify the 'heading' tag in the `taskWork.html` to indicate the result.

## Postprocessing the Task




















A step-by-step demo for building a simple Plugin



setupGrid -> handleOnClick (will broadcast a message using the saveCompletedAttributeWithoutOverride) -> broadcastReceived

broadcastReceived - the broadcast is sent to everyone including ourselves

// getStringAttribute -> global attributes e.g. gridSize -> gets populated in the taskEdit.js 
// getCompletedTaskStringAttribute -> attributes specific to the session e.g. teamX, teamO, value stored in cell[0] -> gets populated in the taskBeforeWork.js