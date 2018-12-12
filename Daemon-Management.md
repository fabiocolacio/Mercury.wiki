# Introduction

Most operating systems provide tools to manage, launch, and kill daemon programs. Mac OS has a service called **launchd**. In the Linux world, there are tools like **Upstart**, **SystemD**, and **sysvinit**, depending on the distribution you are using.

Although you can run mercury independently from these tools, they make managing your server more convenient for you.

# Using Mercury Server With systemd (All Major Linux Distros)

To create a systemd service, you need to create a config file in ``/lib/systemd/system/``. The following is my working example ``/lib/systemd/system/mercury.service``:

```
[Unit]
Description=Mercury Chat Server

[Service]
ExecStart=/usr/local/bin/mercury-server --config /usr/local/share/xyz.fabiocolacio.mercury/config.toml
Type=simple
Restart=always

[Install]
WantedBy=multi-user.target
```

``Restart=always`` ensures that the service will restart if its process ends unexpectedly. The service will start when your machine starts.

You can manually start the service with:

```
sudo systemctl start mercury
```

You can stop the service with:

```
sudo systemctl stop mercury
```

For more information about using systemd services, see [the man page](https://www.freedesktop.org/software/systemd/man/systemd.service.html).

# Using Mercury Server With launchd (Mac OS)

All you have to do to interface Mercury Server with launchd is to create a plist file in ``/Library/LaunchDaemons`` describing how and when launchd should run the server. Here is my ``/Library/LaunchDaemons/xyz.fabiocolacio.mercury-server.plist`` file:

```plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
	<dict>
		<key>Label</key>
		<string>xyz.fabiocolacio.mercury</string>
		<key>Program</key>
		<string>/usr/local/bin/mercury-server</string>
		<key>ProgramArguments</key>
		<array>
			<string>/usr/local/bin/mercury</string>
                        <string>--config</string>
			<string>/usr/local/share/xyz.fabiocolacio.mercury/config.toml</string>
		</array>
		<key>KeepAlive</key>
		<true/>
	</dict>
</plist>
```

The ``KeepAlive`` key specifies that the program should be run as soon as the service is loaded, and that is should be restarted if the process ever dies. The service will start whenever your computer turns on.

You can manually start the service with:

```
sudo launchctl load /Library/LaunchDaemons/xyz.fabiocolacio.mercury.plist
```

Inversely, you can unload the service (also killing running instances) with:

```
sudo launchctl unload /Library/LaunchDaemons/xyz.fabiocolacio.mercury.plist
```

For more information about launchd, see [launchd.info](http://launchd.info)