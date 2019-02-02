At each start of sdaas, a temporary structure in the directory pointed by SD_CACHE (by default ".chache) variable is created. If the directory exists, it is deleted. The SD_CACHE is not delete at sdaas termination allowing to inspect it
in case of problems.

The directory $SD_CACHE contains always:

- a file named session_$$.log where $$ is sdaas process id that contains all sdaas session logs. You can use your
  custom file setting the variable SD_LOG_FILE
- a file named session_$$.debug where $$ is sdaas process id that contains all sdaas debug information You can use your
  custom file setting the variable SD_DEBUG_FILE. This file is normally empty, it is used only if the debugger is activated 
  if the -d option is specified in sdaas startup or if the variable SD_DEBUG has a value > 0.

sdaas creates all needed temporary files in the $SD_CACHE directory; such files are deleted on successful run .
If some error occurs is sdaas processing, only the temporary files related to the last task are retained. If
the debug is active all temporary files are retained. the sesslon log file and the debug file will contain the reference
to temp file path and contents.
