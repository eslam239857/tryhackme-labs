# Corridor

- Room: [TryHackMe | Corridor](https://tryhackme.com/room/corridor)
- Difficulty: Easy

The room is a web app that shows a corridor of doors. Each door links to a room, and the room id in the URL is an MD5 hash. The hashes are of numbers counting up, so the room that holds the flag is the one no door points at: the first number in the sequence.

![the corridor page: every door is a link to a room id](images/01-doors.png)

Step 1: scan the target with nmap

```bash
nmap -sV -sC -Pn 10.113.178.132
```

```text
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-24 15:14 EST
Nmap scan report for 10.113.178.132 (10.113.178.132)
Host is up (0.091s latency).
Not shown: 993 closed tcp ports (reset)
PORT      STATE    SERVICE    VERSION
80/tcp    open     http       Werkzeug httpd 2.0.3 (Python 3.10.2)
|_http-server-header: Werkzeug/2.0.3 Python/3.10.2
|_http-title: Corridor
85/tcp    filtered mit-ml-dev
1117/tcp  filtered ardus-mtrns
9009/tcp  filtered pichat
32772/tcp filtered sometimes-rpc7
50800/tcp filtered unknown
52822/tcp filtered unknown

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
```

Only port 80 answers, and it is a Werkzeug app titled Corridor. Everything else is filtered.

Step 2: open the site and click a door

Visiting the website we see an image showing a bunch of doors. Each of them is clickable, but they all lead to a page showing an empty room. The URL of the room ends in a long hexadecimal string.

Step 3: read the page source

Looking at the source, the doors are an image map, and every `area` carries one of those hex strings as its `href`:

```html
href="/c4ca4238a0b923820dcc509a6f75849b"
```

Those ids look like MD5 hashes.

Step 4: crack one of them

Putting them into CrackStation reveals they are incremental numbers. The ids are the MD5 of 1, 2, 3, 4 and so on.

Step 5: generate the missing room number

Based on this we can try generating other room numbers. We start with 0. We can generate the number with `md5sum`, but must remember not to include a newline.

Step 6: visit the page and read the flag

We visit this page and it gives us the flag:

```text
flag{******}
```

![the chain: one open port, door ids as MD5, CrackStation, then room 0](images/02-md5-chain.png)

The flag is blocked out here the same way it was in my original writeup.

Done.
