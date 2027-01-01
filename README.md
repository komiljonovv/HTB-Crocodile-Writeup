# Hack The Box — Crocodile

![platform](https://img.shields.io/badge/platform-HackTheBox-9FEF00)
![OS](https://img.shields.io/badge/OS-Linux-1793D1)
![difficulty](https://img.shields.io/badge/difficulty-Very%20Easy-2ECC71)

> **Target:** 10.129.1.15 &nbsp; **OS:** Linux (Ubuntu) &nbsp; **Difficulty:** Very Easy &nbsp; **Attack path:** anonymous FTP → leaked credential files → web login → authenticated dashboard leaks the flag

## Summary

Crocodile runs two services: an FTP server (vsftpd 3.0.3) that allows **anonymous** login, and an Apache web server hosting a Bootstrap business template. The FTP share hands out two readable files — `allowed.userlist` and `allowed.userlist.passwd` — which together are a list of usernames and a matching list of passwords. A directory brute force of the web root reveals `login.php`. Pairing a username from the first file with a password from the second (`admin` / `rKXM59ESxesUFHAd`) authenticates successfully; the server redirects to `/dashboard/index.php`, which prints the flag directly on the page.

## 1. Reconnaissance

### Nmap

![nmap](images/t1_nmap.png)

| Port | Service | Version |
|------|---------|---------|
| 21/tcp | FTP | vsftpd 3.0.3 (anonymous login allowed) |
| 80/tcp | HTTP | Apache httpd 2.4.41 ((Ubuntu)) |

The default-script scan (`-sC`) immediately flags `ftp-anon: Anonymous FTP login allowed (FTP code 230)` and lists two files waiting on the share.

## 2. Anonymous FTP — credential harvesting

Logging in with the username `anonymous` (blank password) and downloading both files with `get`:

![ftp + login](images/t2_ftp_login.png)

```
allowed.userlist            allowed.userlist.passwd
--------------------        -----------------------
aron                        root
pwnmeow                     Supersecretpassword1
egotisticalsw               @BaASD&9032123sADS
admin                       rKXM59ESxesUFHAd
```

One list is usernames, the other is passwords. `admin` stands out as the higher-privilege account.

## 3. Web login — authentication

A directory/file brute force of port 80 (`gobuster dir ... -x php`) exposes **`login.php`**. The form posts `Username` / `Password` back to itself. Submitting `admin` with the last password in the list returns a **302 redirect** to `/dashboard/index.php` and sets a `PHPSESSID` cookie — a successful login. Following the redirect with the session cookie renders the dashboard, which prints the flag in its header:

```
Here is your flag: c7110277ac44d78b6a9fff2232434d16
```

## Flag

| Flag | Value |
|------|-------|
| flag | `c7110277ac44d78b6a9fff2232434d16` |

## Task answers

| # | Question | Answer |
|---|----------|--------|
| 1 | What Nmap scanning switch employs the use of default scripts during a scan? | `-sC` |
| 2 | What service version is found to be running on port 21? | vsftpd 3.0.3 |
| 3 | What FTP code is returned for the "Anonymous FTP login allowed" message? | 230 |
| 4 | What username do we provide to log in anonymously? | anonymous |
| 5 | What command downloads the files we find on the FTP server? | get |
| 6 | One of the higher-privilege sounding usernames in `allowed.userlist`? | admin |
| 7 | What version of Apache HTTP Server is running on the target host? | Apache httpd 2.4.41 |
| 8 | What Gobuster switch specifies we are looking for specific filetypes? | `-x` |
| 9 | Which PHP file can we identify that lets us authenticate to the web service? | login.php |

## Remediation

- **Disable anonymous FTP** and never expose credential lists on a reachable share.
- **Never store passwords in plaintext** — hash with bcrypt/argon2 and keep secrets out of the web/FTP roots entirely.
- **Enforce unique, strong credentials** so a leaked list can't be sprayed against the login.
- **Don't render secrets into application responses** (the dashboard should never print the flag).

---

*For authorized Hack The Box lab use / educational purposes only.*
