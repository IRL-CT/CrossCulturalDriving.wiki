# Test Case: Performance (SA Survey, CSV, ReRun)

## Description

This test case is for checking that the data collection tools work appropriately. 

### Precondition

The scene must be built for a headset. This run through needs to be repeated for every scenario and participant location. 

### Assumptions

Study is finalized. 

## Test Steps
These checks have to be run for each scenario. 
| **Steps** | **Check** |
| --- | --- |
|Answer the questionnaire| Going from page to page|
||Use back button on multiple pages|
||Screenshots show correctly|
||Text is fully readable|
|Non-normal execution| Finish scenario by questionnaire|
||Go into same scenario and return to menu (abort) |
||Quit server and reconnect|
|Rerun files| Each scenario is stored in its own .replay file|
||Recorded from start until finish|
||Head rotation is recorded|
||Hand gestures are recorded|
||GPS is recorded|
|CSV log file|Al scenarios are recorded in their own .csv|
||All columns are filled with data|
|QN data|All scenarios are recorded in a .json|
||Proper Json format|


## Expected Result

Each check is passed. 



### Original:
From Hauke : https://github.com/FAR-Lab/CrossCulturalDriving2021/issues/25#issue-1358962319