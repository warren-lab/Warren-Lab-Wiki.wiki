Using the Ubuntu Machine there are specific requirements for Networking

## Checking IP Addresses

### Terminal commands for checking ip address

#### You are looking for the eth0, eno2, or other ethernet interface.
```
ip a
```

#### In addition you are also looking for the Address next to *inet* 
```
inet  X.XXX.XX.XX/XX
```

### Need to check if this is a static IP

#### Make sure that your ethernet name is known or named "OSU" as that is what it is referred to below. 
#### Execute the following command
```
nmcli connection show "OSU"
```
#### now press ENTER until the section around 92-114 where you see a line that says *IP4.ADDRESS[1]*

###### If this field has the address as seen below then the address is static. If not then the address is not static. 
```
IP4.ADDRESS[1]           X.XXX.XX.XX/XX
```

### 


### 