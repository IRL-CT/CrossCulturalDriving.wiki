Here is a simple flow chart:

```mermaid
stateDiagram-v2
    Start --> WAITINGROOM
    WAITINGROOM --> LOADINGSCENARIO : Scenario Button Press
    LOADINGSCENARIO --> LOADINGVISUALS
    LOADINGVISUALS --> READY
    READY --> DRIVE : SHIFT+D
    DRIVE --> QUESTIONS : QN Trigger
    QUESTIONS --> POSTQUESTIONS : QN answered
    POSTQUESTIONS --> WAITINGROOM
    LOADINGVISUALS --> WAITINGROOM : SHIFT+W
    READY  --> WAITINGROOM : SHIFT+W
    DRIVE  --> WAITINGROOM : SHIFT+W
    DRIVE  --> QUESTIONS : SHIFT+Q;
    QUESTIONS  --> WAITINGROOM : SHIFT+W
    Start--> RERUN
```

```mermaid
stateDiagram-v2
    Start --> WAITINGROOM
    WAITINGROOM --> LOADINGSCENARIO : Scenario Button 
    LOADINGSCENARIO --> LOADINGVISUALS : loading Finished
    LOADINGVISUALS --> READY : loading Finished
    READY --> DRIVE : *SHIFT+D*
    DRIVE --> QUESTIONS :  QN -Trigger
    QUESTIONS --> POSTQUESTIONS : QN-Finished
    POSTQUESTIONS  --> WAITINGROOM : 
```