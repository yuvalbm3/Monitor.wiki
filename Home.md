Welcome to the Monitor wiki!

# About the program - 
There is a menu display, the user needs to write the mode he wants to active - 'manual', 'monitor', 'menu', 'exit'.

**menu -** The main menu reaper.

**exit -** the system stops its activity.

**monitor -** For X time that the user enters, the program samples every X time all the services in the computer, and present if there is deference from the last sample. In other words, if there is service that use to run and stopped, or new running service the program will mention it in the log files.

_This mode writes to 2 different log files:_
* _"serviceList" -_ for this log we print all the services that running (each time the last sample), every time this log will filled by our samples, and the samples will save with time stamp.
* _"Statuse_Log.txt" -_ this log file is for follow up, we will print to this file any change the monitor find. (New services or services that stopped)

**manual -** in this mode we use the "serviceList" log file to load 2 samples from different times and compare them. The program gets from the user date and hour for 2 events, load the two samples, and present the difference like the "monitor" mode. If there is no sample from the time the user enters, the program will round it for other sample.

# Libraries - 
**time -** use of "sleep" function, for pausing the service monitoring according to the time set by the user.

**Platform -** use for defining what operation system there is to the user (windows/ linux), and according to that monitor the services.

**Logging -** use for writing into the log files.

**Threeading -** use to active two services parallel.

**Subprocess –** use for monitoring services in Linux system.

**Psutil –** use for monitoring services in Windows system.
