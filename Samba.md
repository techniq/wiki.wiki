Install Samba
```
sudo apt-get update
sudo apt-get samba
```

Set a password for your user in Samba

```
sudo smbpasswd -a <username>
```

`sudo vi /etc/samba/smb.conf`
Once "smb.conf" has loaded, add this to the very end of the file:

```
[<folder_name>]
path = /home/<user_name>/<folder_name>
available = yes
valid users = <user_name>
read only = no
browseable = yes
public = yes
writable = yes
```

Restart samba to re-read the config
`sudo restart smbd`

Test smb.conf for syntax errors
`testparm`

[How to Create a Network Share via Samba via CLI](http://www.jonathanmoeller.com/screed/?p=1590)