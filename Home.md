# Welcome to the Scientific Computing wiki!

## Virtual Private Network

To access a computer connected to the university network, make sure you have Kennesaw State University's VPN installed, see: https://campus.kennesaw.edu/offices-services/uits/security/vpn.php. 

The GlobalProtect VPN will need to be active when you are accessing KSU computers (if you are not on the "KSU" wifi). 

## The UNIX Terminal

A terminal is a text-based interface that allows users to interact directly with a Unix-like operating system (such as Linux or macOS) by typing commands. 

If you have a macOS or Linux computer, then you should already have a terminal application installed. On the MacOS, it's just called "Terminal". 

On Windows, I recommend installing the ubuntu distribution through the "Windows Subsystem for Linux", see https://learn.microsoft.com/en-us/windows/wsl/install. 


Some basic terminal commands are: 

| command | result | 
| --------- | ----------- |
|  ```ls``` | Lists directory contents. |
| ```cd```  | Changes the current directory. | 
| ```pwd``` | Prints the current working directory. | 
| ```mkdir``` |  Creates a new directory. | 
| ```touch``` | Creates a new file or updates the timestamp of an existing file. | 
| ```rm``` | Removes files or directories. | 
| ```cp``` | Copies files or directories. |
| ```mv``` | Moves files or directories. | 
| ```cat``` |  Concatenates and displays the content of files. | 
| ```grep``` | Searches for patterns in files. |
| ```man``` | Displays the manual pages of commands. | 
| ```clear``` | Clears the terminal screen. | 

## Connecting to the KSU Physics Workstation (Timur) for the First Time 

To connect to a remote computer, we use the "Secure Shell Protocol" (ssh), a cryptographic network protocol for operating network services securely over an unsecured network.

To access KSU's Timur:

Using your terminal type:

```ssh -Y username@timur.kennesaw.edu```

where ```username``` is your given username.

Then enter your password. If this is your first time, change your password by typing:

```passwd```

Note that sometimes you may not see a response when typing in a password in the terminal! 

Type

```exit``` to disconnect. 

## Connecting to the KSU Physics Workstation (Timur) in the future

Just follow the procedure above, without using the ```passwd``` command!

## Logging into the JupyterHub Server

1. If you are not on the KSU network while at KSU, you will first need to use the GlobalProtect VPN. If you are at KSU and still can't connect (e.g. you get ```ssh: Could not resolve hostname blah.blah: nodename nor servname provided, or not known''') then try connecting to the VPN. 

2. Open a Terminal *locally* (meaning, on your computer, and *not* while ssh'd into timur!) and create a secure forwarding port by typing:

```ssh -N -f -L 8887:localhost:8000 username@timur.kennesaw.edu```

where ```username``` is your username. You will be asked to enter your password.  

Notes: 
- The password will be hidden, so don't expect any feedback when typing the password!
- If you get an error related to the port ```8887```, try another port, such as ```8888```, ```7777``` or ```8885``` and so on.
- On Windows, it seems like there is no response after entering the password. Simply keep the terminal open and go to the next step. 

3. then navigate with your web browser to:

```localhost:8887```,

(or the appropriate port you attached the remote server to as above). 

This will ask you again for your username and password. If you encounter an error once you reach the page, simply click on the banner (upper left) and start the server again.

4. Open up a JupyterLab file by double-clicking it. This should load the default kernel, which does not have all the packages installed. To make sure you are  using the right kernel, click on the upper-right corner, and choose “Python (CompPhys)”. 

It is recommended that you create new files to write and test code. 

## Cloning the course repositories

To clone the course repositories, ssh into Timur as described above, and type: 

```
git clone https://github.com/apapaefs/ScientificComputing.git
```

This will clone the repository into the directory ```ScientificComputing```.

For the exercises repository (Spring 2026):

```
git clone https://github.com/apapaefs/phys3500k_sp26_exercises
```

You should then be able to see the repositories and their contents in the JupyterLab browser. 

## Keeping the course GitHub repositories up to date. 

To pull a repository, first ssh into Timur:

```
ssh -Y username@timur.kennesaw.edu
```

Then ```cd``` into the directory of the repository that you wish to update. E.g.:

```
cd ScientificComputing
```

or 
```
cd phys3500k_sp26_exercises
```

and type:

```
git pull
```

If all works well, you should be able to see the updated files in your JupyterLab file browser. 

If you run into issues pulling, you probably have made some changes to tracked files on the repository. 

To resolve these, follow the workflow outlined here: https://apapaefs.github.io/ScientificComputing/Chapters/Chapter1/Chapter1.html#git-and-version-control

Start with the "safe options" before you go to the destructive option! 

