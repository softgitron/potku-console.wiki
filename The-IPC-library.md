## General

To avoid setting up manual IPC configuration for each module, a dedicated IPC library will be created for the project.
The aim of the library is to standardize all communication between the modules, regardless of the type of data being sent.

- The actual IPC is handled through Unix Domain sockets
- a separate command for each call
- modules will use only commands that they require
- TODO: add more requirements

## Communication protocol

- TODO: define why separate layers are necessary
- TODO: define how and why each layer formats data

### Control layer

This is the outermost layer and holds all the data necessary to ensure the message is sent and recieved properly by the correct parties.
All information in the control layer will be automatically inserted by the library itself with no module interaction. 
Necessary data is expected to be readble from the module, such as the name.

- Session control header
	- Tells when to begin a new seperate communication session or to close the current one
	- Allows a single module to handle multiple different communications sessions through a single socket
	- Ensures all communication happens within a defined context
- Message sender
	- Name of the module which sent the request
	- Used to tell if the communication came from the expected party
	- Grabbed by the library from the module's info
- Message target
	- Name of the target module which is intended to recieve the message
	- Used in preventing modules from handling unintended information
- Session ID
	- Unique identifier for the current messaging session
	- Ensures that commands are always executed in the correct context
- Message ID
	- Unique message identifier
	- Prevents accidental execution of unintended repeat commands
- Command ID
	- Identifies the command used to send the data
	- Used in detecting if a module tries sending invalid data
- Halt flag
	- Tells if the sending process has halted until a response is recieved
- REST compatability flag
	- Tells if the data can be directly sent out of the REST API
- Main data body
	- See the next section

### Packaging layer

WIP

- http response code
- http headers
- http verb
- http API path

### Data layer

WIP

- the actual message body / data