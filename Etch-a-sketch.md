
## twd38 Will Davis
## pt382 Po Yen Tseng


## Part A. Node Canvas
### 1. Where in this code does the drawing occur?
The drawing occurs in the client.js file.

### 2. What are the inputs to the drawing function?
The inputs to the drawing function are the analog values from the arduino. They are sent to the server.js the form of a comma separated string, split into two values and then piped through the websocket to the client.js.

### 3. How can the screen be cleared?
The screen can be cleared by sending a string with the value ‘rst’ from the arduino to the server.js.

## Part B. Etch a Sketch
### 1. Describe which sensors you are using as inputs and why.
We decided to create a electronic rendition of the original etch-a-sketch. Because of this, we used two potentiometers for the x and y values to represent the classic knobs on the original toy. In order to get the shake to erase function, we used an accelerometer.

### 2. In what format does the server expect the X & Y values from the Arduino?
It expects them to be in the format of a string with the x and y values seperated by a comma. For example: “x,y”

### 3. What else does the Arduino need to do? The sensorCode folder has an almost working example.
The arduino also needs to open a serial communication, read and transmit analog data values and send data in the form of strings to the server.

### 4. What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code? Why?
In the sense of web development, letting the client side to do the calculation, although not necessary faster, but saves server computing cost, however, the sketch API read strings for position so it would be awkward to map values from string data to integer format and back to string again. The ideal solution might be sending integer data from the inputs to server, do the mapping in client side and stringnify for sketch position API.

### 6. How often do you need to be sending data from the Arduino?
It is not necessary to be sending data when there is no change in the analog values on the arduino. Because of this, we look for a change in data values before sending data. 

### 7. Include a copy of the Arduino code, and a copy of your Server and client side code.

link to video [video](https://youtu.be/0HLYQ19VzLI)

Client.js
```Javascript
var Red =  '#ff0000'; // This is the drawing color
var Green =  '#00ff22';  // This is the drawing color
  
var radius = 3;           // Constant radio for the line
var socket = io();        // websocket to the server
var previousPosition=[0,0]; // previous position to draw a line from
var ctx = Sketch.create(); //Creating the drawing context
var firstMessage=true;    // What the first message, to start on the first value

    ctx.container = document.getElementById( 'container' ); //reference drawing canvas
    ctx.autoclear= false; // making sure it stays
    ctx.retina='auto';
    ctx.setup = function() { console.log( 'setup' );} // Setup all variables
    ctx.keydown= function() { if ( ctx.keys.C ) ctx.clear();} // handeling keydowns

    socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
    });

    socket.on('new-pos', function(data) { // handling new sensor values
      newPosition = [String(parseInt(data[0])+200), String(parseInt(data[1]))];
      color_choice = data[2];
      console.log(newPosition)
      //TODO: Map the incoming 10-bit numbers to the height and width of the screen.
      // See https://github.com/soulwire/sketch.js/wiki/API for sketch references

      if(firstMessage){ // if its the first message store that value as previous
        firstMessage=false;
        previousPosition=newPosition;
      }else{ // any other message we use to draw.
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';
        if (color_choice=="Red") {
          ctx.fillStyle = ctx.strokeStyle = Red;
        }else{
          ctx.fillStyle = ctx.strokeStyle = Green;
        }
        ctx.lineWidth = radius;
        ctx.beginPath();  //begin a adrawing
        ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
        ctx.lineTo( newPosition[0],  newPosition[1]); // to
        ctx.stroke(); // and only draw a stroke
        previousPosition=newPosition; // update to the new position.
       }
    });

```

Server.js
```Javascript

var express = require('express'); // web server application
var app = express(); // webapp
var http = require('http').Server(app); // connects http library to server
var io = require('socket.io')(http); // connect websocket library to server
var serverPort = 8000;
var serialPort = require('serialport'); // serial library
var readLine = serialPort.parsers.Readline; // read serial data as lines

//---------------------- WEBAPP SERVER SETUP ---------------------------------//
// use express to create the simple webapp
app.use(express.static('public')); // find pages in public directory


// start the server and say what port it is on
http.listen(serverPort, function() {
  console.log('listening on *:%s', serverPort);
});
//----------------------------------------------------------------------------//


//---------------------- SERIAL COMMUNICATION --------------------------------//
// start the serial port connection and read on newlines
const serial = new serialPort('/dev/ttyUSB0', {
 baudRate:115200

});
const parser = new readLine({
  delimiter: '\r\n'
});

// Read data that is available on the serial port and send it to the websocket
serial.pipe(parser);
parser.on('data', function(data) { // on data from the arduino
  if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }else{ // any other data we try to forward by spliting it
    var transmitData = [data.split(',')[0],data.split(',')[1],data.split(',')[2]];

    io.emit('new-pos', transmitData);
     console.log(transmitData);
  }
});
//----------------------------------------------------------------------------//


//---------------------- WEBSOCKET COMMUNICATION -----------------------------//
// this is the websocket event handler and say if someone connects
// as long as someone is connected, listen for messages
io.on('connect', function(socket) {
  console.log('a user connected');
  io.emit('reset'); // call reset to make sure the website is clean

// if you get the 'disconnect' message, say the user disconnected
  io.on('disconnect', function() {
    console.log('user disconnected');
  });
});

```