Having to run uvicorn manually is annoying and not maintainable.
Instead, you should have `systemd` automatically start it at boot for you.

We can have `systemd` handle lauching uvicorn by creating a unit file for it.
Create a new file called `etebase_server.service` and paste in the following.
Don't forget to set the correct path to your installation and to your venv, as well as the correct user and group.


```
[Unit]
Description=Execute the etebase server.

[Service]
User=etebase
Group=etebase
WorkingDirectory=/path/to/etebase
ExecStart=/path/to/etebase/venv/bin/uvicorn etebase_server.asgi:application --uds /tmp/etebase_server.sock

[Install]
WantedBy=multi-user.target
```

Note that we directly run the uvicorn which is located in our virtual environment (at `/path/to/etebase/venv`).
If your virtual environment is located elsewhere, be sure to update this.

Next, copy this to `/etc/systemd/system/`.
`systemd` should now be able to start it.
By also enabling it, it will launch at boot.

```
$ sudo cp etebase_server.service /etc/systemd/system
$ sudo systemctl start etebase_server
$ sudo systemctl enable etebase_server
```

Check to see if it worked!
If it didn't work, use the command `sudo systemctl status etebase_server` to see what went wrong.
