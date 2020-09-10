Code Model or Script pack is believed to be an original iteration of what during development became [AgentLab](https://github.com/Smartkin/twinsanity-editor/wiki/Game's-script-system-(AgentLab)-operations). The item contains a pack of scripts where each script has an ID and a list of commands so the structure is very simple.

4 byte header where in the 3rd byte is the amount of scripts in the pack.
Then come the scripts. First a list of commands in the script which gets closed off with the ID of the script.
After reading the whole pack a pack ends with a list of script commands, currently their usage is unknown.