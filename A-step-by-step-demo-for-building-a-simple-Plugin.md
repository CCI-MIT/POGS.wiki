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
In this section, we will talk about the script(s) and HTML files that the subjects would interact with. The two most important ones are the taskWork.html (https://github.com/CCI-MIT/POGS/blob/master/src/main/resources/plugins/ticTacToePlugin/taskWork.html) and the taskWork.js (https://github.com/CCI-MIT/POGS/blob/master/src/main/resources/plugins/ticTacToePlugin/taskWork.js).

### The HTML file
For the Tic Tac Toe plugin, we mainly have two <div> tags - one to display the status of the game and the second containing the actual grid. Reading th

## Postprocessing the Task




















A step-by-step demo for building a simple Plugin



setupGrid -> handleOnClick (will broadcast a message using the saveCompletedAttributeWithoutOverride) -> broadcastReceived

broadcastReceived - the broadcast is sent to everyone including ourselves

// getStringAttribute -> global attributes e.g. gridSize -> gets populated in the taskEdit.js 
// getCompletedTaskStringAttribute -> attributes specific to the session e.g. teamX, teamO, value stored in cell[0] -> gets populated in the taskBeforeWork.js