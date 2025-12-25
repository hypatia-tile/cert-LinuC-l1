# What are UIDs in Linux?


Reference: [#What_are_UIDs_in_Linux](https://www.voxfor.com/how-to-get-and-understand-user-ids-uids-in-linux/#What_are_UIDs_in_Linux)
Linux was designed from the ground up to be a multi-user operating system.

Now I have created a new user, whose name is `newuser`,
the home directory is `/home/group01` and the default shell is `/bin/bash`.

```sh
$ sudo adduser -s /bin/bash -d /home/group01 newuser
```


