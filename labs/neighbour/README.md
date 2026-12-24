# Neighbour

- Room: [TryHackMe | Neighbour](https://tryhackme.com/room/neighbour)
- Difficulty: Easy

The room is a small "Authentication Anywhere" web service: a login page, and a profile page behind it that takes the user from the URL. That parameter is the whole bug.

![the Neighbour attack chain: recon, source comment, guest login, then user=admin](images/01-attack-chain.png)

Step 1: recon with gobuster

```bash
gobuster dir -u http://10.113.134.215/ -w /usr/share/wordlists/dirb/common.txt
```

The run finds `/index.php` and two directories, and a lot of 403s:

```text
/.htaccess            (Status: 403) [Size: 279]
/.hta                 (Status: 403) [Size: 279]
/.htpasswd            (Status: 403) [Size: 279]
/assets               (Status: 301) [Size: 317] [--> http://10.113.134.215/assets/]
/db                   (Status: 301) [Size: 313] [--> http://10.113.134.215/db/]
/index.php            (Status: 200) [Size: 1357]
/server-status        (Status: 403) [Size: 279]
```

Gobuster also printed two `timeout occurred during the request` errors mid-run, on the words `applications` and `cfusion`. Those are slow requests rather than findings, so they are not in the list above.

Step 2: read the page source

Open `http://10.113.134.215/` and view the page source. There is a comment left in the HTML:

```html
<!-- use guest:guest credentials until registration is fixed. "admin" user account is off limits!!!!! -->
```

So there is a working account, `guest:guest`, and the same comment also names the account we are not supposed to touch.

Step 3: log in as guest

Log in with `guest:guest`. After login, the profile page is:

```text
http://10.113.134.215/profile.php?user=guest
```

Step 4: change the user parameter to admin

Change `guest` to `admin` in the URL and load it again:

```text
http://10.113.134.215/profile.php?user=admin
```

The page comes back with admin's profile instead of ours:

> Hi, admin. Welcome to your site. The flag is: flag{******}

![the same guest session asking for user=admin and getting admin's page with the flag](images/02-idor-request.png)

The flag is blocked out here the same way it was in my original writeup.

### Root Cause

The application trusts a user-controlled URL parameter to identify the requested profile, without verifying whether the authenticated user has permission to access that resource.

### Remediation

- Enforce server-side authorization checks on every profile request.
- Derive the authenticated user's identity from the server-side session.
- Verify resource ownership or explicit access permissions.
- Do not rely on client-controlled parameters for authorization decisions.
- Implement role-based access control (RBAC) for privileged accounts.

Done.
