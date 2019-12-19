The Javascript defined for TaskPlugins is run on the server using [Rhino Engine by Mozilla](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Rhino) and results are returned to the browser. This happens in the runners defined in the package `edu.mit.cci.pogs.runner`. The JavaScript Engine is defined in the `edu.mit.cci.pogs.runner.AbstractJavascriptRunner` class.


During the creation of a TaskPlugin configuration, you can specify three type of scripts to run: Script to run before work, Script to run after work and Script to score. Each of these scripts run in a separate runner on the backend. The mapping is as follows:

* Script to run before work -> edu.mit.cci.pogs.runner.TaskBeforeWorkRunner
* Script to run after work -> edu.mit.cci.pogs.runner.TaskAfterWorkRunner
* Script to score ->  edu.mit.cci.pogs.runner.ScoringRunner

## TaskBeforeWorkRunner and TaskAfterWorkRunner

These are two seperate classes but perform similar functions. The runnable gets a list of completed or yet to begin tasks, then checks of them have a script assigned to them, and then executes it

```java
for (CompletedTask ct : taskWrapper.getCompletedTasks()) {
    if (taskConfiguration.getAfterWorkScriptId() == null) {
        this.runScript(this.taskPlugin.getTaskAfterWorkJsContent(), ct);
    } else {
        ExecutableScript es = executableScriptDao.get(taskConfiguration.getAfterWorkScriptId());
        this.runScript(es.getScriptContent(), ct);
    }
}
```

## ScoringRunner

If a no scoring script is defined, the runner will just look for a "TaskScore.js" file under the plugin folder and run it as such. If defined, the script Id will be used to get and run that script. 

```javascript
if (this.taskPlugin.isScriptType()) {
    if (taskConfiguration.getScoreScriptId() == null) {
        this.runScript(this.taskPlugin.getTaskScoreJsContent(), ct);
    } else {
        ExecutableScript es = executableScriptDao.get(taskConfiguration.getScoreScriptId());
        this.runScript(es.getScriptContent(), ct);
    }
} 
```
Otherwise if no script is defined at all, an external scoring will be used. 

```javascript
else {
    if (taskConfiguration.getScoreScriptId() == null) {
        completedTaskService.scoreCompletedTask(ct, taskWrapper);
    } else {
        ExecutableScript es = executableScriptDao.get(taskConfiguration.getScoreScriptId());
        this.runScript(es.getScriptContent(), ct);
    }
}
```