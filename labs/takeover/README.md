# TakeOver

- Room: [TryHackMe | TakeOver](https://tryhackme.com/room/takeover)
- Difficulty: Easy

The room is a subdomain enumeration challenge. `futurevera.thm` is a space research company rebuilding its support department, and black hats have told the CEO they can take over something and are asking for a ransom. What they can take over is a subdomain whose DNS record still points at an AWS S3 bucket that nobody owns any more.

![the TakeOver attack chain: room hint, support subdomain, certificate names, the second subdomain over HTTP, and the S3 endpoint behind it](images/01-attack-chain.png)

Step 1: guess the support subdomain

From the room description, we learned that the company is rebuilding its support department. Therefore, there is likely a subdomain for it:

```text
support.futurevera.thm
```

Step 2: add the domains to /etc/hosts

```bash
sudo nano /etc/hosts
```

Add the lab machine IP for both names:

```text
10.113.152.41   futurevera.thm  support.futurevera.thm
```

Then check the file:

```bash
cat /etc/hosts
```

```text
127.0.0.1       localhost
127.0.1.1       kali
::1             localhost ip6-localhost ip6-loopback
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters
10.113.152.41   futurevera.thm  support.futurevera.thm
```

Step 3: open the site and view its certificate

Open `https://support.futurevera.thm` in the browser and click **View certificate**.

Step 4: find the second subdomain in the certificate

If we go a little lower on the certificate, we can find an alternative subdomain. A certificate lists every name it is valid for, and this one carries a second name under `futurevera.thm` that the site never links to.

Step 5: add the new subdomain to /etc/hosts

```bash
cat /etc/hosts
```

```text
127.0.0.1       localhost
127.0.1.1       kali
::1             localhost ip6-localhost ip6-loopback
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters
10.113.152.41   futurevera.thm support.futurevera.thm secre******.support.futurevera.thm
```

Step 6: open the new subdomain on port 80, not 443

Now let's see what we can find on it using a web browser. The subdomain has to be opened on port 80, not port 443, so change the URL from `https://` to `http://`.

Step 7: the flag is in the URL

We are redirected to an AWS web server, and the page is not found. The flag is in the URL:

```text
flag{******}.s3-website-us-west-3.amazonaws.com
```

So the subdomain the black hats can take over is the one that points at that S3 website endpoint, and the flag is the unclaimed bucket name.

![how a DNS record left pointing at a bucket nobody owns becomes a subdomain takeover](images/02-dangling-dns.png)

The flag is blocked out here the same way it was in my original writeup.

Done.
