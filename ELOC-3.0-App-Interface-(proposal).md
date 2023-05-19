# ELOC 3.0 command API

## Command structure
Every command has to follow this scheme:

`<command> <parameter> <parameter> <parameter>\n`

All commmands are terminated with '\n'

## Device response
All commands have a response in the following format:

`<ECODE>:<CMD>:<RESPONSE>\r\n`

with:
* `<ECODE>`: Error code in format "E0000" ('E', 4 digigts code):  E0000: No error, any non 0000 code will indicate an error
* `<CMD>`: the command which triggered this response
* `<RESPONSE>`:
  * if `<ECODE>` != E0000: error message as string
  * if `<ECODE>` == E0000: response to command, could be:
    * empty for command only command
    * a single value
    * JSON format (e.g. config, status, etc.)