# Accessing Timur: 

## Accessing for the first time

First login to the server and clone the repository. 

Using your terminal (Windows 11/MacOS X and all Linux distributions come with a terminal, just search for "Terminal" to access it) type:

```ssh -Y username@timur.kennesaw.edu```

where ```username``` is your given username.

Then enter your password. If this is your first time, change your password by typing:

```passwd```

In your home directory (i.e. the default directory when you are logged in), clone the repositories: 

```git clone https://github.com/apapaefs/phys3500k_sp25.git```

and 

```git clone https://github.com/apapaefs/phys3500k_sp25_solutions.git```

## Synchronizing the repositories

Whenever you need to synchronize the local versions of the repositories with the remote repository:

After logging into timur via ```ssh -Y username@timur.kennesaw.edu```, change into the directory of the repository you wish to synchronize: 

```cd phys3500k_sp25```

```git pull```

Note that if there are changes to the files, then a conflict will be detected. In that case, you can reset the repository by executing:

```git stash```

## Logging into the JupyterHub Server:

1. If you are not on the KSU network while at KSU, you will first need to use the GlobalProtect VPN.

2. Open a Terminal *locally* on your computer and create a secure forwarding port by typing:

```ssh -N -f -L 8887:localhost:8000 username@timur.kennesaw.edu```

where ```username``` is your username. You will be asked to enter your password.  

Notes: 
- The password will be hidden, so don't expect any feedback when typing the password!
- If you get an error related to the port ```8887```, try another port, such as ```8888``` or ```7777```.
- On Windows, it seems like there is no response after entering the password. Simply keep the terminal open and go to the next step. 

3. then navigate with your web browser to:

```localhost:8887```,

(or the appropriate port you attached the remote server to as above). 

This will ask you again for your username and password. If you encounter an error once you reach the page, simply click on the banner (upper left) and start the server again.

4. Open up a JupyterLab file by double-clicking it. This should load the default kernel, which does not have all the packages installed. To make sure you are  using the right kernel, click on the upper-right corner, and choose “Python (CompPhys)”. 

It is recommended that you create new files to write and test code. You can always download the files locally before you submit them. 