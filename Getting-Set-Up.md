## Installing Dependencies

### Server (Rover) software
*TODO: Real install instructions for all of these things*
* A webserver with PHP fast-CGI (tested on Lighttd)
* PHP
* Redis
* Python 2
* MPEG streamer

### Used in client web interface
* Blockly

### Robot hardware options
* Next Thing Co. C.H.I.P
* Beaglebone Black (untested at the moment)
* Raspberry Pi (untested at the moment)

## Getting the Source
```
$ git clone https://git.io/rovercode.git
$ cd rovercode
$ git clone https://github.com/aninternetof/blockly
$ https://github.com/google/closure-library.git
```

## Trying It Out
### First, on the robot...
* Start redis on its default port
* Start mpg-streamer on port 8080
* start rover-service.py
*TODO: Start all of these things from the rover service*

### Then, on your PC or tablet...
Point your browser to your robot's IP address