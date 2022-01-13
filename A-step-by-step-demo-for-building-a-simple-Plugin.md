In this step-by-step demo, we are building a simple Tic Tac Toe POGS Plugin. This exercise is expected to expose you to all the necessary building blocks in the process of developing a POGS Plugin. We've divided this document into the 3 broad categories of code a developer would have to write and since these blocks are sequential we suggest that you cover these sections in order

## Setting up the Task

## The Task itself

## Postprocessing the Task




















# A step-by-step demo for building a simple Plugin



setupGrid -> handleOnClick (will broadcast a message using the saveCompletedAttributeWithoutOverride) -> broadcastReceived

broadcastReceived - the broadcast is sent to everyone including ourselves

// getStringAttribute -> global attributes e.g. gridSize -> gets populated in the taskEdit.js 
// getCompletedTaskStringAttribute -> attributes specific to the session e.g. teamX, teamO, value stored in cell[0] -> gets populated in the taskBeforeWork.js