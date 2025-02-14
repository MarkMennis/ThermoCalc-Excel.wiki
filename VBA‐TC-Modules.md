# VBA-TC Modules

ThermoCalc-Excel mirrors ThermoCalc's macro approach by using Modules to advance through a project. 

### Supported Modules 
* [SCHEIL](#scheilmodule) 
* [SYS](#systemmodule) 
* [DATABASE](#databasemodule) 


<a name="scheilmodule"/>

## SCHEIL Module 
###### Standard Commands
| ThermoCalc Commands| VBA |
|:-------------------|:---:|
| CALCULATE_FROM_START_TEMPERATURE|
|EVALUATE_SEGREGATION_PROFILE|EvaluateSP|
|GLOBAL_MINIMIZATION|GlobMin|
|LIQUID_PHASE_NAME|
|SAVE_FILE_NAME|
|SET_NUMERICAL_LIMITS|
|SKIP_STEP_CALCULATION|
|SOLUTE_TRAPPING|
|START_WIZARD|_Custom Command_|
|TEMPERATURE_STEP|TempStep|
|TERMINATION_CRITERIA|
|TEST_INTERVAL_FOR_GLOBAL|
|USE_BACK_DIFUSSION|

###### Custom Commands
| VBA Commands | Operation |
|--------------|-----------|
|Start|Initiates the START_WIZARD|
|DefineSystem|Defines system in START_WIZARD|


<a name="systemmodule"/>

## SYS Module 
|ThermoCalc Commands| VBA |
|:---|:---:|
|ABOUT
|BACK
|CLOSE_FILE
|DISPLAY_LICENSE_INFO
|EXIT
|GOTO_MODULE|Go|
|HELP (? And ??)
|HELP
|HP_CALCULATOR
|INFORMATION
|MACRO_FILE_OPEN
|OPEN_FILE
|SET_COMMAND_UNITS
|SET_ECHO
|SET_GES_VERSION
|SET_INTERACTIVE
|SET_INTERACTIVE_MODE
|SET_LOG_FILE
|SET_PLOT_ENVIRONMENT
|SET_TC_OPTIONS
|STOP_ON_ERROR

<a name="databasemodule"/>

## DATABASE Module 
###### Standard Commands
|ThermoCalc Commands| VBA |
|:---|:---:|
|AMEND_SELECTION
|APPEND_DATABASE|Append
|DATABASE_INFORMATION
|DEFINE_ELEMENTS|DefineElements
|DEFINE_SPECIES
|DEFINE_SYSTEM
|GET_DATA|GetData
|LIST_DATABASE
|LIST_SYSTEM
|REJECT|RejectPhases
|RESTORE|RestorePhases
|SET_AUTO_APPEND_DATABASE
|SWITCH_DATABASE|SwitchDatabase

###### Custom Commands
| VBA Commands | Operation |
|--------------|-----------|
|Database_Hub|Read Database from Hub|
|DatabaseMob|Reads Mobility Database from Hub|
|Elements|Extracts all Included Elements|
|Composition|Extracts the Composition for all Included Elements|
|Phases|Extracts all Included Elements|
|Define|Automatically Defines Database|


