## Linux
```
sudo apt install cifs-utils
sudo mkdir /mnt/lunabot
sudo mount -t cifs -o rw,user=luna //<GET_IP_FROM_DISCORD>/lunabotics_drive /mnt/lunabot
# all the data should be available in the /mnt/lunabot folder
```

## Windows

Open file explorer.

Right click on "network", map network drive

Address is `\\<GET_IP_FROM_DISCORD>\lunabotics_drive`

Click "connect using different credentials"

Type in username and password


## MacOS

In finder, go to Go -> connect to server.

Type in smb://<GET_IP_FROM_DISCORD>/lunabotics_drive

Type in login credentials