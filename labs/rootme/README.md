# RootMe

- Room: [tryhackme.com/room/rrootme](https://tryhackme.com/room/rrootme)

Step1: click run

## enumeration the endpoint and files, use Gobuster

```bash
gobuster dir -w /usr/share/wordlists/dirb/common.txt -u http://ip-lab/
```

![the gobuster scan finding /panel and /uploads](images/01-gobuster.png)

go to the http://ip-lab/panel

you can see

![the panel page](images/02-panel.png)

now, you can upload php reverse shell

you can git php shell from this website http://pentestmonkey.net/tools/web-shells/php-reverse-shell

![the upload form](images/03-upload.png)

and try change file  extension from php to phtml or php7 , or php5

![the upload rejected for the php extension](images/04-extension.png)

now .php5 is true

Now we start a netcat listener on the port we specified in our reverse shell file:

![the netcat listener on port 9001](images/05-netcat.png)

Then we browse to the /uploads directory on the web server (we found this directory with our gobuster scan!). There we click on the file we just uploaded. Then we switch back to the terminal that had our netcat listener and we see we have a shell!

![the reverse shell connected back](images/06-shell.png)

After some looking around, I find the user flag in the “/var/www” directory.

![the user flag in /var/www](images/07-user-flag.png)

Now we need to find a way to leverage python to give us root access. This is where https://gtfobins.org/ comes in handy.

GTFOBins is a publicly maintained reference that documents how standard Unix binaries (like python, bash, find, or vim) can be leveraged for privilege escalation, restricted shell escapes, or file access when they are available with elevated privileges.

Search for ‘python’ in the ‘Filter’ box, then click ‘Shell’.

![searching python in GTFOBins and opening Shell](images/08-gtfobins-shell.png)

After clicking on ‘Shell’, towards the top of the page, click on the ‘SUID’ tab to view the payload we are going to use.

![the SUID tab with the payload](images/09-gtfobins-suid.png)

payload

```bash
python -c 'import os; os.execl("/bin/sh", "sh", "-p")’
```

This command will:

- `python` — Runs the Python interpreter
- `c` — Tells Python to execute the following code directly from the command line, instead of running a script file
- `import os` — Imports Python’s os module, which provides access to low-level operating system functions.
- `os.execl()` — System call wrapper that replaces the current process with a new executable while inheriting the current process’s privileges. In other words, Python stops existing, and /bin/sh takes its place.
- “/bin/sh” — The shell binary we want to execute.
- “sh” — The name the program sees itself as (conventional and required).
- “-p” — Tells the shell to preserve privileges. (most important part)

After running the command your ‘$’ prompt will disappear, but you will now be ‘root’. Run:

```bash
whoami
```

to confirm.

Now all that is left to do is find ‘root.txt’ the same way we found ‘user.txt’.

```bash
find / -type f -name root.txt
```

Once found, ‘cat’ out the results.

```bash
cat /root/root.txt
```

![whoami, the root.txt search and the root flag, blocked out](images/10-root-flag.png)

Congratulations! You have rooted another machine. Keep up the great work!
