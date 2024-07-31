# Special agent `_rmx_agentAgent`

The agentAgent is an agent that spawns upon request further VMs running agents. The agentAgent is normally not used alone. The sessionAgent, if configured (i.e. `localAgentsConfig` permits it), will run the agentAgent when needed.

## Parameters

 - `app`: the target app
 - `localAgentsConfig`: the topic path where to install the service
 - `database`: the URL of the remote DB (optional)
 - `extraEnv`: extra environment passed to the started agents

## Output

None.

## Idle action

The agentAgent also prints a message
```
{ _rmx_type: "msg_vm_invoke": ..., name: ..., env: ... }
```
denoting an action to be called after the agentAgent returns. This action first installs the service.