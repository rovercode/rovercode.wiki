## How to Contribute
* Join [the mailing list](http://rovercode.org/cgi-bin/mailman/listinfo/developers) and say hello on [our chat](https://gitter.im/aninternetof/rovercode)

* [Get set up](https://github.com/aninternetof/rovercode/wiki/Getting-Set-Up)

* Pick a feature you want to implement or a bug you want to fix from [the issue tracker](https://github.com/aninternetof/rovercode/projects/1).

* Create a feature/my_feature or a fix/fix_some_bug branch off of the development branch

* Make a pull request against development of your feature or fix branch

## Status
Blockly is usable, but with lots of features ready to be added. [The bug tracker](https://github.com/aninternetof/rovercode/projects/1) shows all of our ideas so far. 

Our current major step is to move the back-end from PHP to something more modern and fun (probably python Flask?).

## Roadmap
Here are the most important files.
* www/mission-control.html -- the main interface
* www/css/mission-control.css -- styling for the main page
* www/js/mission-control.js -- javascript for the main page (mostly loading and saving designs)
* www/js/blockly-api.js -- the interface between the sandboxed javascript and the real world
* www/blockly/blocks/* -- the the blocks
* www/blockly/generators/* -- the code generators for the blocks
* www/*.php -- functions called by the client and dump events into the redis queue
* rover-service/rover-service.py -- the service-side service that listens to the redis queue for commands and sends sensor events

## Coding Standard
* Python indentation is 4 spaces
* Line endings are LF, not CRLF (though at the moment you'll see CRLF around -- please fix it when you see it!)
