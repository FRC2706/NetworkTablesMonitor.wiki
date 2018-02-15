# This page goes in to detail about how to use the basic functionality of NetworkTablesMonitor

## Setting up
The setup for NetworkTablesMonitor is very simple.

First head over to [releases](https://github.com/FRC2706/NetworkTablesMonitor/releases) and download the latest release binaries.

Alternatively you can download the repository as a .zip and build from source.

### Building from source
First head over to [the repo](https://github.com/FRC2706/NetworkTablesMonitor) and click **Clone or download** then click **Download ZIP**

Now download a unzipping tool
(I recommend [7zip](http://www.7-zip.org/))

Now unzip the downloaded code

Open the folder you unzipped the code to

Open a command line
### Windows
Type `cmd` into the path bar in the file explorer

Now type `gradlew build` and hit enter

The built .jar file will be in a folder named "output" in the directory you unzipped the files to

### Other OS

It should be pretty similar on other OS but idk what the difference would be.


## Basic Usage

**This program is designed for use with the First NetworkTables library**

The first thing you will need to know how to do is connect to a server/start a server

### Connecting to a server

This is very simple, 
If you are connecting to a robot you can enter your team number into the first box and hit `Use team #`
Alternatively if you wish to connect to something that is not a robot simply type in the IP address into the second box and hit `Use IP`

### Starting a server

NetworkTablesMonitor makes this extremely simple, simply hit `Start Server`


Now that you know how to connect to a server/start a server lets get into the basics.

## Using the GUI

The GUI is designed to be easy to use,


### Reading data

The large box is where all the NetworkTables data goes, the data is displayed in the format of `table/subtable...:value`

If you want to read arrays refer to [Array usage](https://github.com/FRC2706/NetworkTablesMonitor/wiki/Array-usage)

### Filters

There is also a box labelled `Filter:`, this box allows you to filter the data that is displayed, just type in a table and it will only show values in that table and its subtables


### Using `Save` and `Load`

The `Save` and `Load` buttons are very easy to use,

To use the `Save` button simply click it and select a path and it will save the current NetworkTables values to a file,

To use the `Load` button simply click it and select a path and it will load all the data in the file into NetworkTables

### Editing data

Editing data in NetworkTables is also very easy to do with NetworkTablesMonitor,
Simply enter a table to push the value to under `Table:` (Note: if this is blank it will push to the root table)
Then enter a key to push the data to in the box labeled `Key:`
Then enter a value to push in the box labeled `Data:`
Then click `Push`

If you want to push an array refer to [Array usage](https://github.com/FRC2706/NetworkTablesMonitor/wiki/Array-usage)