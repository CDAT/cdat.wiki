Buildbot configuration
==============================

UV-CDAT uses [Buildbot](http://buildbot.net/) for
continuous integration testing. This page explains how to add a new build slave
to the UV-CDAT buildbot configuration. The buildbot master
server is deployed at [Kitware](http://www.kitware.com/).
Any changes to the buildbot configuration will require
a restart of the main server. Please contact:

  * Sankhesh Jhaveri `<sankhesh.jhaveri@kitware.com>`

to add your slave configuration to the master server and re-deploy it.

Currently, buildbot 0.8.10 is the preferred version.

What is buildbot?
=================

Buildbot is a tool which uses buildslaves to run various build configurations
("builders") on behalf of projects. The buildmaster watches for changes
(typically in source repositories) and adds them to a queue for schedulers to
hand off the buildslaves to run. These builders report their progress back to
the buildmaster which uses "status" watchers to be able to do things such as
report to IRC, show a webpage, etc.

The setup used here is that each machine describes a set of builders to build
for each project on itself. These builders are built up using information from
the project and slave using a "buildset" to describe the selection of features
from the project to use. This allows the project configuration to describe what
it really means to have a "python" build rather than each machine copying the
same CMake variables all over the place. Instead, a buildset contains "python"
and the project describes what that means.

Adding a Test Machine (buildslave)
==================================

Please follow the steps outlined in this section to add a new machine as a build
slave to the buildbot configuration.

* [Slave configuration](#slave-configuration)
* [Install buildslave](#install-buildslave)
* [Create slave](#create-slave)
* [Run buildslave](#run-buildslave)
* [Setup buildslave service](#buildslave-as-a-service) (Optional)

Slave configuration
-------------------

Please send the following information to one of the administrators listed above:

* **Name**: Usually the hostname but can be any unique slave identifier
* **OS**: linux, osx, windows
* **Distribution**: 'arch-2016-x86_64', 'osx-10.7-x86_64', 'windows7-win64', etc.
* **Compiler**: gcc-5.1.1, clang-7.0.2, etc.
* **CMakeRoot**: Prefix path for CMake (typically, `/usr`)
* **Configure flags**: CMake options all builds on this slave should receive
  -  `CMAKE_CXX_FLAGS: -Wall -Wextra -Wshadow -Woverloaded-virtual -Wno-deprecated -Wno-unknown-pragmas`
  -  `CMAKE_C_FLAGS: -Wall -Wextra -Wshadow -Wno-unknown-pragmas`
* **Custom build flags**: Flags to pass to the build tool ('-j5 -l5')
* **Maximum parallel level**: Maximum number of ctest tests that can run at the same time on this machine.
* **Environment**: Custom environment variables that must be set for the build to
  run properly. ('DISPLAY', 'PATH', 'LD_LIBRARY_PATH', etc)
* **Exclusions**: Tests to exclude on this machine

### Buildsets

Each buildslave can build and test different configurations of the project.
These different configurations are called buildsets. Please send a list of
buildsets in the format described below:

* **Buildset 1**:
  - **BuildType**: Debug, Release, RelWithDebugInfo, etc.
  - **BuildMode**: DEFAULT, LEAN, FULL
  - **GUI**: Build Qt GUI (ON / OFF)
  - **Custom CMake options**: `CDAT_BUILD_XX:BOOL=OFF`, etc. for this buildset

* **Buildset 2**: ...

* **Buildset 3**: ...

Install buildslave
------------------

Create a directory that can be considered as the root directory that buildbot
watches and creates builds in. We'll refer to this directory as `buildslave-root`
from here on.

On OS X and Linux machines, the buildslave can be installed in a virtual
environment. We'll refer to this directory as `buildslave-venv` from now on.

Typical values:

* `buildslave-root : $HOME/dashboards`
* `buildslave-venv : $HOME/buildslave-venv`

### Windows

For Windows, the following will be necessary:

  * [Python](https://www.python.org/downloads/release/python-279/)
  * [PyWin32](http://sourceforge.net/projects/pywin32/files/pywin32/Build%20219/)
  * [pip](https://pip.pypa.io/en/latest/installing.html)

These tools must be installed as an administrator (especially PyWin32).
If not, you may get error messages with trying to spawn the process stating the
following despite having installed PyWin32:

    error in RunProcess._startCommand
      NotImplementedError: spawnProcess not available since pywin32 is not installed.

This seems to get addressed if PyWin32 is installed using an administrator
account.

Once you have these, run:

```batch
> path/to/pip install buildbot-slave==0.8.10
```

This will install the buildslave daemon.

### OS X

Run:

```sh
$ easy_install install pip
$ pip install virtualenv
$ virtualenv path/to/buildslave-venv
$ path/to/buildslave-venv/bin/pip install buildbot-slave==0.8.10
```

### Linux

Install `virtualenv` through the package manager followed by:

```sh
$ virtualenv path/to/buildslave-venv
$ path/to/buildslave-venv/bin/pip install buildbot-slave==0.8.10
```

Create slave
------------

Next, run the following:

### Windows

```sh
$ path/to/buildslave.bat create-slave path/to/buildslave-root kwrobot02:19989 $machine $password
```

### OS X or Linux

```sh
$ path/to/buildslave-venv/bin/buildslave create-slave path/to/buildslave-root kwrobot02:19989 $machine $password
```

where,

`$machine` is the name of the machine as reported in the
[Slave Configuration](#slave-configuration) step above (it doesn't need
to match the hostname).

`$password` should be a secure password that is used by buildbot for web
authentication. It is recommended to use alphanumeric characters for the
password. Send the password to one of the administrators at the
top of this file.

There will be `info/admin` and `info/host` files created in the buildslave-root
directory, which should be modified as directed within those files.
The information from these files will appear on the buildbot web interface.

On Windows, it is recommended to put the buildslave-root in a place with a
short path to it. Some projects (e.g., Visual Studio) cannot cope with the long
paths generated by buildbot. See also the `dirlen` keyword argument to the
`projects.make_builders` function to use shorter names for the build
directories.

Run buildslave
--------------

If running buildslave manually, it should be started after every reboot.

### Windows

#### Start buildslave

```sh
$ /path/to/buildslave.bat start /path/to/buildslave-root
```

#### Stop buildslave

```sh
$ /path/to/buildslave.bat stop /path/to/buildslave-root
```

### OS X or Linux

#### Start buildslave

```sh
$ /path/to/buildslave-venv/bin/buildslave start --nodaemon /path/to/buildslave-root
```

#### Stop buildslave

```sh
$ /path/to/buildslave-venv/bin/buildslave stop /path/to/buildslave-root
```

It is recommended that machines run buildslave at boot as the correct user so
that after a power outage, things continue to work without human intervention.

Buildslave as a service
-----------------------

The buildslave service should be set up so that it runs whenever the machine is
restarted. This allows the dashboards to run with a minimum of maintenance when
the power goes out.

### Windows

Use Task Manager to set up a service as the user which will run the dashboards.
The important settings:

  * General > Run as the `dashboard` or `kitware` user
  * General > "Run only when user is logged in"
  * Triggers > "At log on" of the user
  * Actions > "Start a program"
    - `path/to/buildslave.bat start path/to/buildslave-root`
  * Settings > **uncheck** "Stop the task if it runs longer than"
  * Settings > "Do not start a new instance" in the last dropdown

The administrator should set it up so that this user is automatically logged in
when the machine reboots:

  * Run `control userpasswords2` and uncheck "Users must enter a user name and
    password to use this computer"
  * Launch "Local Security Policy" as an administrator (found in Control Panel
    > System and Security, click on "Administrative Tools")
  * Under Local Policies > User Rights Assignment, add the user to the "Log on
    as a batch job" policy

### OS X

OS X uses launchd to run services. The
[LaunchControl](http://www.macupdate.com/app/mac/46921/launchcontrol)
application makes dealing with it easier. Use it to create a task:

  * The command should be `/absolute/path/to/buildslave-venv/bin/buildslave start path/to/buildslave-root`
  * Save the outputs to files (*StandardErrorPath*)
  * Add *RunAtLoad*
  * Add *ProcessType* to be "Standard"

The user does *not* need to log in automatically. An example launchd plist file
is as follows:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>local.startup.buildbot</string>

  <key>UserName</key>
  <string>kitware</string>

  <key>GroupName</key>
  <string>staff</string>

  <key>KeepAlive</key>
  <dict>
    <key>SuccessfulExit</key>
    <false/>
  </dict>

  <key>WorkingDirectory</key>
  <string>/Users/kitware/dashboards/buildslave-root</string>

  <key>ProgramArguments</key>
  <array>
    <string>/Users/kitware/dashboards/buildslave-venv/bin/buildslave</string>
    <string>start</string>
    <string>--nodaemon</string>
    <string>/Users/kitware/dashboards/buildslave-root</string>
  </array>

  <key>RunAtLoad</key>
  <true/>

  <key>StandardErrorPath</key>
  <string>/Users/kitware/dashboards/buildbot.err</string>

  <key>StandardOutPath</key>
  <string>/Users/kitware/dashboards/buildbot.out</string>
</dict>
</plist>
```

### Linux

Linux has various tools to manage system services. The two main ones are
`systemd` and `sysvinit`.

#### systemd

Drop a `buildbot-slave.service` file into
`/etc/systemd/system/default.target.wants` with the contents:

```systemd
[Unit]
Description=Buildbot for dashboards

[Service]
Type=simple
User=kitware

WorkingDirectory=/home/kitware
ExecStart=/absolute/path/to/buildslave-venv/bin/buildslave start --nodaemon /home/kitware/dashboards/buildslave-root
ExecStop=/absolute/path/to/buildslave-venv/bin/buildslave stop /home/kitware/dashboards/buildslave-root

[Install]
WantedBy=multi-user.target
```

Adjust paths, username, etc. as needed. The only restriction is that
`ExecStart=` and `ExecStop=` command lines must start with absolute paths. See
`systemd.unit(5)` and `systemd.exec(5)` for more options which may be required.
For example, `Requires=` and `After=` might be used in the `[Unit]` section to
start up a VNC server for the buildslave. It should start on a reboot, but may
be started manually with:

```sh
systemctl start buildbot-slave.service
```

To start and stop the slave periodically, `.timer` units may be used:

`/etc/systemd/system/default.target.wants/buildbot-daily-stop.timer`:

```systemd
[Unit]
Description=Daily stop for buildbot

[Timer]
OnCalendar=*-*-* 21:00:00
Unit=buildbot-slave-stop.service

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/default.target.wants/buildbot-daily-start.timer`:

```systemd
[Unit]
Description=Daily start for buildbot

[Timer]
OnCalendar=*-*-* 08:00:00
Unit=buildbot-slave.service

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/buildbot-slave-stop.service`:

```systemd
[Unit]
Description=Buildbot stop for dashboards

[Service]
Type=oneshot
ExecStart=/usr/bin/systemctl stop buildbot-slave.service
```

A reboot should get everything working, but they may also be started manually:

```sh
systemctl start buildbot-daily-start.timer buildbot-daily-stop.timer
```

#### sysvinit

Find a script to drop into `/etc/init.d/buildslave` which does the required
incantations. Probably best to copy from an existing one, but an example script which works on Ubuntu is:

```sh
#! /bin/sh
### BEGIN INIT INFO
# Provides:          skeleton
# Required-Start:    $remote_fs $syslog
# Required-Stop:     $remote_fs $syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Example initscript
# Description:       This file should be used to construct scripts to be
#                    placed in /etc/init.d.
### END INIT INFO

# Author: Foo Bar <foobar@baz.org>
#
# Please remove the "Author" lines above and replace them
# with your own name if you copy and modify this script.

# Do NOT "set -e"

# PATH should only include /usr/* if it runs after the mountnfs.sh script
PATH=/sbin:/usr/sbin:/bin:/usr/bin
DESC="buildslave for UV-CDAT"
NAME=buildslave
SCRIPTNAME=/etc/init.d/$NAME

# Read configuration variable file if it is present
[ -r /etc/default/$NAME ] && . /etc/default/$NAME

# Load the VERBOSE setting and other rcS variables
. /lib/init/vars.sh

# Define LSB log_* functions.
# Depend on lsb-base (>= 3.2-14) to ensure that this file is present
# and status_of_proc is working.
. /lib/lsb/init-functions

#
# Function that starts the daemon/service
#
do_start()
{
        # Return
        #   0 if daemon has been started
        #   1 if daemon was already running
        #   2 if daemon could not be started
        su -c "exec /absolute/path/to/buildslave-venv/bin/buildslave start /absolute/path/to/buildslave-root" kitware
}

#
# Function that stops the daemon/service
#
do_stop()
{
        # Return
        #   0 if daemon has been stopped
        #   1 if daemon was already stopped
        #   2 if daemon could not be stopped
        #   other if a failure occurred
        su -c "exec /absolute/path/to/buildslave-venv/bin/buildslave stop /absolute/path/to/buildslave-root" kitware
}

case "$1" in
  start)
        [ "$VERBOSE" != no ] && log_daemon_msg "Starting $DESC" "$NAME"
        do_start
        case "$?" in
                0|1) [ "$VERBOSE" != no ] && log_end_msg 0 ;;
                2) [ "$VERBOSE" != no ] && log_end_msg 1 ;;
        esac
        ;;
  stop)
        [ "$VERBOSE" != no ] && log_daemon_msg "Stopping $DESC" "$NAME"
        do_stop
        case "$?" in
                0|1) [ "$VERBOSE" != no ] && log_end_msg 0 ;;
                2) [ "$VERBOSE" != no ] && log_end_msg 1 ;;
        esac
        ;;
  restart)
        #
        # If the "reload" option is implemented then remove the
        # 'force-reload' alias
        #
        log_daemon_msg "Restarting $DESC" "$NAME"
        do_stop
        case "$?" in
          0|1)
                do_start
                case "$?" in
                        0) log_end_msg 0 ;;
                        1) log_end_msg 1 ;; # Old process is still running
                        *) log_end_msg 1 ;; # Failed to start
                esac
                ;;
          *)
                # Failed to stop
                log_end_msg 1
                ;;
        esac
        ;;
  *)
        echo "Usage: $SCRIPTNAME {start|stop|restart}" >&2
        exit 3
esac

:
```

Once that is done, run:

```sh
sudo update-rc.d buildslave defaults
```

and hope for the best. Or upgrade to Debian Jessie or Ubuntu 14.10 and use
systemd.
