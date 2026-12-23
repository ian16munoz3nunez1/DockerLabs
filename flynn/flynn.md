# 🐳 DockerLabs - Flynn


# 📌 General information

| Machine | Difficulty | Author  | Target IP  | Category               |
| ------- | ---------- | ------- | ---------- | ---------------------- |
| Flynn   | Easy       | 4nonymo | 172.17.0.2 | Service: ssh (22 port) |

![](flynn_docker.png)


# 🎯 Objective

Identify exposed services, detect vulnerabilities, and gain access to the target system.


# 🛠️ Tools

- ***ping***: Connectivity and range check
- ***nmap***: Port and services scanning, recognition and alternative ssh brute force attack
- ***curl***: web requests
- ***wget***: file download from server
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


# 🌐 Web discovery

Let's check what is in the web page with `curl`

```bash
curl -i http://172.17.0.2
```

![](img_4.png)

`curl` returns a web page that shows title ***flynn*** and the following image

![](flynn.png)

There's any result running a web enumeration with `gobuster`

![](img_5.png)

We can download the image using `wget`

![](img_6.png)

We do not obtain results using `exiftool` and `steghide` tools as well

![](img_7.png)

![](img_8.png)


# 💣 Brute Force Attack

Since we did not find hints or other results with web discovery, we can use the flynn user to execute an `hydra` command as follows

![](img_9.png)

With this brute force attack, we obtain the ssh credentials to connect to server

![](img_10.png)


# 📈 Privilege escalation

Once we connect successfully to server, we can start the privilege escalation, we can start with `sudo -l`

![](img_11.png)

And we see that we can run `/usr/bin/env` as `sudo` with `flynn` user

So we execute an interactive shell with command

```bash
sudo env /bin/bash
```

![](img_12.png)

And we get the ***root access***

We can also check the `/root` directory, and we found the `password.txt` file, that contains

![](img_13.png)

The links are:

- ![YouTube video](https://youtu.be/Qeh3E67brBs?si=tEFp_SmOfV1iwUvk)
- [Internet page](https://www.google.com/search?client=firefox-b-e&hs=1XSq&channel=entpr&udm=2&fbs=ABfTbFUDadgeu2mn4mYJ8iEZ1GUDd8ABuXxNzQEi57SWOuuPdfVFhgBbO079P_7XyIRUXsGD3WYkjpd1kQvRnhWpFJrtgY0k5GY6IkuMyvMrVyK-pvBN-hfFhXbhv7ECfhl5wus7xVWUWU_poJv5u9VmQ8qa8zo4YyPaSUPU_apVMs7_2lU80-V6f2UcZ4NohHo_d1w1X5sEPNtBT6-weq8TPy5Wii_rAA&q=killing-the-bug+tron+encom&sa=X#sv=CAMSURoyKhBlLVdUdEFiNUhETy1TeWNNMg5XVHRBYjVIRE8tU3ljTToONGZEWUNIWVh1aTMwd00gBCoXCgFzEhBlLVdUdEFiNUhETy1TeWNNGAEwARgHIN-5op0KSggQAhgBIAIoAQ)


# 🔑 Key points

- Vulnerable password in SSH service
- Easy access to possible system users in web page
- Password same as username
- The SSH configuration fails to limit authentication attempts
- `env` command enabled to run as `root`


# ☠️ Impact

- Full system compromise.
- Root level access obtained.


# 🔐 Mitigation

- Use stronger password.
- Add account lockout.
- Use ssh key authentication.
- Use a password that is different from the username
- Take care of what appears on web pages.


# 📜 Conclusion

Target machine exploited successfully

1. Indentify open ports.
2. Web requests to server
3. Using `hydra` or for a brute-force attack through ssh.
4. Valid credentials detection.
5. Connecting via ssh with found credentials.
6. Privilege escalation using `env` as `root`