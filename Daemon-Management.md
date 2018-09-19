# Introduction

Most operating systems provide tools to manage, launch, and kill daemon programs. Mac OS has a service called **launchd**. In the Linux world, there are tools like **Upstart**, **SystemD**, and **sysvinit**, depending on the distribution you are using.

Although you can run mercury-server independently from these tools, they make managing your server more convenient for you.

# Using Mercury Server With launchd

All you have to do to interface Mercury Server with launchd is to create a plist file in ``/Library/LaunchDaemons`` describing how and when launchd should run the server.

Here is my ``/Library/LaunchDaemons/xyz.fabiocolacio.mercury-server.plist`` file:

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
			<string>/usr/local/bin/mercury-server</string>
			<string>/usr/local/share/xyz.fabiocolacio.mercury/config.toml</string>
		</array>
		<key>KeepAlive</key>
		<true/>
	</dict>
</plist>
```

Make sure that the ``program`` value points to the correct location of your ``mercury-server`` binary.

The ``KeepAlive`` key specifies that the program should be run as soon as the service is loaded, and that is should be restarted if the process ever dies. The service will start whenever your computer turns on.

You can manually start the service with:

```
sudo launchctl load /Library/LaunchDaemons/xyz.fabiocolacio.mercury-server.plist
```

Inversely, you can unload the service (also killing running instances) with:

```
sudo launchctl unload /Library/LaunchDaemons/xyz.fabiocolacio.mercury-server.plist
```

For more information about launchd, see [launchd.info](http://launchd.info)