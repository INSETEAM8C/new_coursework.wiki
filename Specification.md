This specification got team 8C to think about how the program may function, and which functionality it should include (which, hopefully, is reflected in the design documents)

### Initial specification (subject to (and likely to) change):
If the user has a windows, UNIX or Linux system, the program will boot using a .exe file, located in the download location which the user defines. The user has a choice of accessing 3 types of charts, each of which displays a different screen. When the user clicks, the corresponding screen is initialized and appears. 

There are a variety of homogeneous buttons on each GUI, each of which are handled by the Swing API - these include buttons, jFrames and text entry boxes which process user data (see low fed designs). When the user wants to create a chart, they must first load or create a file, which needs to have the correct syntax to be fully functional. If the file does not exist or has incorrect syntax, an error message will appear. Whether the file exists or not and the syntax checking are controlled by the same method.

When a user enters a value into a text box (see design), the program checks to see if the values are legal. If they are, and the ‘ID’ value is not already implemented or is null, the task will be auto-scheduled, and the entire task will appear in the text area above it. If the task is in between existing tasks (i.e. there are 40 tasks, and user wants to add something to task 3), they will be able to, and a method which parses the file to find a location for the text entry to go will control this.

The text area which reads all details of the file can be interacted with to remove information from the file, or if new information is added, refresh to re-read data from the file (this will make the program less memory-hungry because less time is spent constantly refreshing). 

Each of the charts will use the available data in different ways, with some charts only requiring data from some of the text file, and others requiring all the data from the text file. Common data will be used throughout. Pre-determined methods (created with JFreeChart and Swing graphics) will parse the file and parameters, and give different outputs depending on the output required.

The WBT:
The Process identifier and process name will be required to parse correctly, and will be passed to parameters responsible for creating the charts. The tiers of the entities will be determined based on the process identifier. 

The PERT:
The Process identifier, process name, start date and end date of processes, predecessors and time span will be required to parse correctly, and will be passed to parameters responsible for creating the charts. The tiers of the entities will be determined based on the process identifier and the pre-requisites

The GANTT:
The Process identifier, process name, start date and end date of processes, predecessors and time span are required to produce the GANTT. An algorithm will determine the length of the bars which are required and the order of the processes will directly taken from the text file, in the order which they appear.

For all charts: Each line of a file will be parsed independently and stored in an array. The charts will be created on the screen as the file is parsed. Consequently, the speed of the program depends entirely on the specifications of the end user’s machine. 

Created charts will stay on the screen until the user tries to exit, at which point a dialog box will appear which will ask if they would like to save an image of their chart. If they press ‘no’, the latest information will be stored in a file automatically. Consequently, no data will be lost.

Buttons on the charts give different behaviors to the user, and the functionality of most buttons is controlled by predetermined code, defined by Swing and ourselves in a GUI class. This includes buttons responsible for: going to a homepage, refreshing the text area, adding text to the text area, removing from the text area, loading a new file and producing a new graph (from common data). How the data from these are handled depends entirely on the purpose of the button, and modules will be created which offer functionality for each button.

