# 🐳 DockerLabs - Vacaciones


# 📌 General information

| Machine | Difficulty | Author               | Target IP  | Category               |
| ------- | ---------- | -------------------- | ---------- | ---------------------- |
| Trust   | Very easy  | El Pingüino de Mario | 172.17.0.2 | Service: ssh (22 port) |

![](trust.png)


# 🎯 Objective

Identify exposed services, detect vulnerabilities, and gain access to the target system.


# 🛠️ Tools

- ***ping***: Connectivity and range check
- ***nmap***: Port and services scanning, recognition and alternative ssh brute force attack
- ***curl***: web requests
- ***hydra***: ssh brute force attacks


# 🔌 Ports

| Port | Service |
| ---- | ------- |
| 22   | ssh     |


# 🩻 Network scan with ***nmap***

First, search for reachable hosts with
```bash
nmap -sn 172.17.0.0/24
```

![](img_1.png)


# 📡 Connectivity with ***ping***

```bash
ping -c4 172.17.0.2
```

![](img_2.png)


# 🩻 Port scan with ***nmap***

Scan target host ports using `nmap` with

```bash
nmap -p- -Pn -sS -sV -sC -O 172.17.0.2
```

![](img_3.png)


# 🌐 Web enumeration

After validating host opened ports, let's enumerate the web paths in target host using `gobuster` as follows

![](img_4.png)

Using this command we have an error during enumeration, so we exclude the length `10701`

![](img_5.png)

In `secret.php` endpoint, we found the `mario` user, we can use `mario` as username and the `rockyou.txt` wordlist for a brute force attack


# 💣 Brute Force Attack

Execute the `hydra` command as follows

```bash
hydra -l mario -P /usr/share/wordlists/rockyou.txt -t 4 -v ssh://172.17.0.2
```

![](img_6.png)

We can connect through ssh using the found credentials

![](img_7.png)

# 📈 Privilege escalation

Once we connect with the ***mario*** user credentials we can start the privilege escalation, using `sudo -l` we obtain

![](img_8.png)

And we can see that the user `mario` is able to run vim command as `sudo` so we can execute an interactive shell through `vim` command as follows

```bash
sudo vim -c ':!/bin/bash'
```

![](img_9.png)

And now we have ***root access***


# 🔑 Key points

- Vulnerable password in SSH service
- Easy access to possible system users in web page
- The SSH configuration fails to limit authentication attempts


# ☠️ Impact

- Full system compromise.
- Root level access obtained.


# 🔐 Mitigation

- Use stronger password.
- Add account lockout.
- Use ssh key authentication.
- Take care of what appears on web pages.


# 📜 Conclusion

Target machine exploited successfully

1. Indentify open ports.
2. Web requests to server
3. Using `hydra` or `medusa` for a brute-force attack through ssh.
4. Valid credentials detection.
5. Connecting via ssh with found credentials.
6. Privilege escalation using `vim`

