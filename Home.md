# Mininet Project # 

***
### Overview
This project was meant to simulate a streaming application using mininet (the standard mininet VMware image) and Python. Here there are three hosts, A, B, C. A simulates our player, B is our device and C is a server. The interaction goes as follows:

* A asks C for a list of files to stream (in this case text files)
* C fetches this list by asking B for the list of files it has
* A chooses a file to stream
* B and C interact to stream the file one character at a time
* A can pause and play to interrupt and resume the entire streaming process
* Finishing the file resets the stream and asks the user to stream a new file