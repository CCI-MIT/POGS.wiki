# A step-by-step demo for building a simple Plugin



setupGrid -> handleOnClick (will broadcast a message using the saveCompletedAttributeWithoutOverride) -> broadcastReceived

broadcastReceived - the broadcast is sent to everyone including ourselves

// getStringAttribute -> global attributes e.g. gridSize -> gets populated in the taskEdit.js 
// getCompletedTaskStringAttribute -> attributes specific to the session e.g. teamX, teamO, value stored in cell[0] -> gets populated in the taskBeforeWork.js