# Linux Beginner Guide: From Windows User to IT Professional

You have used Windows as a consumer. This guide gives you the mental model, the handful of commands and the habits needed to be useful on a Linux box in an IT role. Commands target Ubuntu (Debian family).

**p/s: practice in a VM, on a spare machine, or in WSL (run `wsl --install` in PowerShell). Not on a machine you care about.**

## 1. What Linux Actually Is

Linux is the kernel, the core that talks to the hardware. A distribution (distro) bundles that kernel with tools, a package manager and sane defaults. Ubuntu, Debian, Red Hat and Rocky are all distros. Servers usually have no desktop at all: just a terminal, reached over SSH.

### Why IT cares

- Most servers, cloud workloads and containers run Linux.
- A lot of network and infrastructure gear (switches, firewalls, console servers) drops you into a Linux shell for troubleshooting or recovery.
- It is scriptable and everything is text, so the skills transfer between distros and vendors.

## 2. The Mindset Shift

**Rule of thumb: if something is configured, there is a text file for it. Devices, processes and settings all show up as files.**

| Windows | Linux |
|---|---|
| Drive letters (C:\, D:\) | One tree starting at /. Extra disks are mounted into it |
| Backslash paths: C:\Users\me | Forward slash paths: /home/me |
| Not case sensitive | Case sensitive: Report.txt and report.txt are different files |
| Registry and Control Panel | Plain text config files, mostly in /etc |
| Administrator (UAC prompt) | root user. Use sudo for one command at a time |
| Download an .exe or .msi | Package manager (apt) installs from trusted repositories |
| cmd / PowerShell | bash: text in, text out |
| Recycle Bin | None. rm is permanent |

## 3. The Filesystem Map

Everything hangs off /. ~ means your home folder, and hidden files start with a dot (e.g. .bashrc). Windows equivalents are approximate, but they help you orient.

| Path | What lives there | Rough Windows idea |
|---|---|---|
| / | Root of everything | C:\ |
| /home | User home folders, e.g. /home/alice | C:\Users |
| /root | Home folder of the root user (not the same as /) | Administrator profile |
| /etc | System and application config files | Registry, ProgramData |
| /var/log | Log files | Event Viewer |
| /var | Data that changes: logs, caches, queues | ProgramData |
| /usr | Installed programs and libraries | Program Files |
| /bin, /sbin | Essential commands (links into /usr on modern Ubuntu) | System32 |
| /opt | Third-party software installed outside apt | Program Files |
| /tmp | Temporary files, cleared on reboot | %TEMP% |
| /mnt, /media | Where extra disks and USB drives get mounted | Drive letters |
| /dev | Devices as files, e.g. /dev/sda is a disk | Device Manager |
| /proc | Live view of the kernel and processes | None |

## 4. Your First Minutes in the Terminal

### Reading the prompt

```shell
alice@lab-server:~$
```

That is user@hostname:current-folder followed by the prompt symbol. $ means a normal user, # means root. When you see #, slow down.

### Moving around

```shell
pwd            # where am I
ls             # list files
ls -la         # long list, including hidden files
cd /etc        # go to an absolute path
cd ..          # up one level
cd ~           # back to home
cd -           # back to the previous folder
```

An absolute path starts with / and works from anywhere. A relative path does not, and is read from where you are now.

### Getting unstuck

```shell
Tab            # autocomplete files and commands
Up arrow       # previous commands
Ctrl+C         # cancel the running command
clear          # clear the screen
man ls         # manual page (q to quit)
ls --help      # quick usage summary
```

**p/s: in most Linux terminals Ctrl+C cancels, it does not copy. Copy is Ctrl+Shift+C, paste is Ctrl+Shift+V.**

## 5. Working with Files

### Create, copy, move, delete

```shell
mkdir projects             # new folder
touch notes.txt            # new empty file
cp notes.txt backup.txt    # copy
mv backup.txt old.txt      # rename (or move)
rm old.txt                 # delete, permanently
rm -r projects             # delete a folder and everything in it
```

**Warning: there is no Recycle Bin. rm deletes immediately. Check the path before pressing Enter, and take extra care with -r and sudo.**

### Reading files

```shell
cat notes.txt                 # print the whole file
less /var/log/syslog          # scroll (q quits, / searches)
head -n 20 notes.txt          # first 20 lines
tail -n 20 notes.txt          # last 20 lines
tail -f /var/log/syslog       # follow a log live (Ctrl+C to stop)
```

### Editing and searching

```shell
nano notes.txt                  # Ctrl+O saves, Ctrl+X exits
grep "error" notes.txt          # lines containing 'error'
grep -ri "timeout" /etc/ssh     # search a whole folder, any case
find /etc -name "*.conf"        # find files by name
```

nano is enough for now. vim can wait.

### Pipes and redirects

| feeds the output of one command into the next. > writes output to a file (overwriting it) and >> appends.

```shell
ps aux | grep ssh             # processes, filtered to ssh
ls -l > files.txt             # save a listing to a file
echo "hello" >> notes.txt     # add a line to the end of a file
```

## 6. Users, Permissions and sudo

Every file has an owner, a group and a set of permissions for owner, group and everyone else. Read it with ls -l.

```shell
ls -l backup.sh
-rwxr-xr-- 1 alice devs 1024 Nov 12 09:30 backup.sh
```

Breaking that line down:

| Part | Meaning |
|---|---|
| - | Type: - is a file, d is a directory |
| rwx | Owner (alice) can read, write, execute |
| r-x | Group (devs) can read and execute |
| r-- | Everyone else can only read |

Numbers add up: read = 4, write = 2, execute = 1. So rwx = 7, r-x = 5, r-- = 4, and rwxr-xr-- is 754.

| Mode | Means | Typical use |
|---|---|---|
| 755 | rwxr-xr-x | Scripts and folders |
| 644 | rw-r--r-- | Normal files |
| 600 | rw------- | Private files, e.g. SSH keys |

```shell
chmod 644 notes.txt                # set permissions by number
chmod +x script.sh                 # make a script executable
sudo chown alice:alice notes.txt   # change owner and group
```

### sudo

sudo runs one command as root, then drops back to your normal user. Prefer it over logging in as root. Your account must be in the sudo group.

```shell
whoami                 # which user am I
id                     # my user, groups and IDs
sudo apt update        # one command, as root
```

**p/s: "Permission denied" means wrong owner, a missing r/w/x bit, or you need sudo. Check ls -l first. chmod 777 "fixes" it by letting everyone write, and creates a bigger problem.**

## 7. Installing Software with apt

Instead of hunting for installers, you ask the package manager. It pulls signed packages from trusted repositories and handles dependencies.

```shell
sudo apt update            # refresh the package catalog
sudo apt upgrade           # install available updates
apt search htop            # look for a package
sudo apt install htop      # install it
sudo apt remove htop       # uninstall it
sudo apt autoremove        # clean up leftovers
```

**p/s: update refreshes the list, upgrade installs the updates. They are not the same command. Red Hat family distros use dnf instead, e.g. sudo dnf install htop.**

## 8. Processes and Services

### Processes

```shell
ps aux           # every running process
top              # live view (q quits). htop is nicer if installed
kill 1234        # ask process 1234 to stop
kill -9 1234     # force it. Last resort
pkill firefox    # stop processes by name
```

### Services

A service (daemon) is a background program, the same idea as a Windows service. On Ubuntu, systemd manages them through systemctl.

```shell
systemctl status ssh              # is it running?
sudo systemctl start ssh          # start now
sudo systemctl stop ssh           # stop now
sudo systemctl restart ssh        # stop then start
sudo systemctl enable ssh         # start at every boot
sudo systemctl enable --now ssh   # enable and start in one go
```

### Logs

```shell
journalctl -u ssh -n 50           # last 50 log lines for one service
journalctl -f                     # follow all logs live
tail -f /var/log/syslog           # same idea, plain file
```

**p/s: service names differ between distros. The SSH service is ssh on Ubuntu and Debian, sshd on Red Hat family.**

## 9. Networking Basics

```shell
ip a                          # interfaces and IP addresses
ip route                      # routing table, shows the default gateway
resolvectl status             # which DNS servers are in use
ss -tulpn                     # listening ports (sudo shows process names)
curl -I https://example.com   # fetch just the HTTP headers
hostname                      # this machine's name
ssh alice@10.0.0.5            # remote login
```

If the network seems down, work up the stack one layer at a time:

1. Do I have an IP address? Run ip a.
2. Can I reach my gateway? Ping the address shown by ip route.
3. Can I reach the internet by IP? Run ping -c 4 8.8.8.8.
4. Does DNS work? Run ping -c 4 example.com. If step 3 passed and this fails, it is DNS.
**p/s: Linux ping runs forever unless you limit it. Use -c 4 for four packets, or Ctrl+C to stop.**

## 10. Good Habits

- Read the whole error message. It usually names the file and the line.
- Check the logs before guessing.
- Look a command up with man or --help before running something copied from the internet.
- Do not paste commands you do not understand, especially with sudo or curl piped into bash.
- Back up before you edit a config: cp file file.bak. Snapshot the VM before anything risky.
- Change one thing at a time, and test after each change.
- Write down what worked. Your future self is the main audience.

## 11. Windows to Linux Cheat Sheet

| Task | Windows | Linux |
|---|---|---|
| List files | dir | ls -la |
| Current folder | cd | pwd |
| Clear screen | cls | clear |
| Copy a file | copy | cp |
| Move or rename | move, ren | mv |
| Delete a file | del | rm |
| Show a file | type | cat, less |
| Search inside files | findstr | grep |
| Find a file | dir /s | find |
| IP configuration | ipconfig | ip a |
| Routing table | route print | ip route |
| Open ports | netstat -ano | ss -tulpn |
| List processes | tasklist | ps aux, top |
| Kill a process | taskkill /PID | kill PID |
| Run as admin | Run as administrator | sudo |
| Manage services | services.msc, sc | systemctl |
| View logs | Event Viewer | journalctl |
| Install software | installer, winget | apt install |
| Restart | shutdown /r /t 0 | sudo reboot |
| OS version | winver | cat /etc/os-release |
| Disk space | This PC | df -h |
| Memory | Task Manager | free -h |

*Break something in the VM, read the error, fix it. That is the course.*
