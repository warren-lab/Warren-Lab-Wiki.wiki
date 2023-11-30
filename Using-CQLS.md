# File Transfer with CQLS

## **CQLS account setup**
### First you will need to request a CQLS account
- https://shell.cqls.oregonstate.edu/access/

### After sending the form to have your account created then install the following:
```
sudo apt install cifs-utils
```
### Next once you have received an email with your temporary password then ssh into the server using the shell.cqls.oregonstate.edu and establish your permanent password.

#### Use the following for the initial ssh, where *port #* is the number of the port that was provided in the initial email.
```
ssh -p [port #] [user]@shell.cqls.oregonstate.edu
```
#### To close this instance use the following:
```
exit
```

## **ssh configuration**

After establishing that you can connect to the host we will then create a configuration file to speed up the connection process.

Before proceeding further make sure that you are in a new terminal and have exited out of the prior ssh instance


### Within your linux account you will then create an ssh config file
#### Go to the proper directory

```
cd .ssh
```
### Create the Config File:

```
touch config
```

### Change the permissions:
#### Make the config file have chmod 600

```
chmod 600 config
```
### Make changes to the ssh config file
#### Then using nano or your editor of choice go into the config file

```
nano config 
```

#### In nano set the following:
##### username is your osu username
##### port # is the port number mentioned in the initial email
```
Host cqls_files
   Hostname files.cqls.oregonstate.edu
   User [username]
   Port [port #]

Host cqls_shell
   Hostname shell.cqls.oregonstate.edu
   User [username]
   Port [port #]

```

##### A config file may already exist and if so that is perfectly fine but ensure that you will have the proper configuration of the file…with the proper username listed 


### Next do a test to make sure you can ssh into the shell section of the server

```
ssh cqls_shell 
```

### The test if you can ssh into the file transfer section of the server

```
ssh cqls_files 
```

When using **cqls_shell** or **cqls_files** make sure to use your **CQLS password**.

### Then do a test of the rsync with a test folder (transfer_imgs) to the server
```
time rsync  -av --progress transfer_imgs cqls_files:/nfs7/HORT/Warren_Lab
```
<br>

#### This command provides an ending output on time and amount of bytes sent and how fast it was…

## **To Mount Samba to Machine:**

### First in your home directory create a directory called cqls_share
```
mkdir cqls_share
```

Now mount to this directory

```
sudo mount -t cifs -o rw,domain=onid,username=[osu_username] //files.cqls.oregonstate.edu/nfs7 ~/cqls_share
```
#### You will be provided a prompt to input your osu onid password...
```
pass input
```

#### Then need to unmount this drive from the machine...
```
sudo umount ~/cqls_share
```

<br>

## **Creating Desktop Shortcut to Access Command Line**
### NOTE: This might already be created!
```
nano Warren_Lab_CQLS.desktop
```

added the following:
```
Name=Warren Lab CQLS
Comment=Opens Terminal to Warren Lab Sub Directory of CQLS Mount
Exec=gnome-terminal --working-directory=/home/[user_name]/cqls_share/HORT/Warren_Lab
Terminal=false
Type=Application
Icon=utilities-terminal
```

then made sure permissions were set so it is executable

finally made sure that you right click the program and set it as "Allow executing file as program"


## **Now open this Desktop App**
Should be directed into cqls share

There is a possible error that might occur with this which requires you to just be patient and wait for the files to populate

In addition you could also access the Warren_Lab directory via the file explorer gui as well


After Opening the Desktop App you can now perform folder deletions and execute file transfers via rsync

### Deleting Files using Samba Connection
- navigate to the file or folder in question

- If it is a folder then do:
    ```
    sudo rm -rf [folder_name]
    ```

- If it is a file then do:
    ```
    sudo rm [file_name]
    ```

- Sudo is necessary for this

### Using Rsync
The instructions for using Rsync are the same.
```
    time rsync  -av --progress path_to_folder cqls_files:/nfs7/HORT/Warren_Lab
```
- Note:
    - testing showcases that 188 mbps from local machine to server

### Rsync will be the command that will be used for any necessary file transfers


Issues And Solutions:
- How to add a quick link to Warren Lab?
    - Solution here…
- Group says Hort or something else when adding file or directory?
    - To resolve this issue use
        - Chwon or chgrp command
- TBD...

- Issues with not being able to log into Samba Share?
