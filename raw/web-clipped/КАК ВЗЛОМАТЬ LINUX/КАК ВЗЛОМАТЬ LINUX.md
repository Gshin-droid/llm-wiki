---
title: "\"КАК ВЗЛОМАТЬ LINUX\""
source: "https://www.youtube.com/watch?v=KAq7MwkoFR8"
author:
  - "[[Просто Devops]]"
published: 2026-11-15
created: 2026-11-16
description: "Бесплатный первый шаг по Linux: https://prostodevops.ru/l/yt-vzlomDevOps буткемп: https://prostodevops.ru/l/yt-vzlom-butkempДиагностика по девопсу: https://prostodevops.ru/l/youtube-diagnostika-vzl"
tags:
  - "clippings"
url: "\"https://www.youtube.com/watch?v=KAq7MwkoFR8\""
fetched: " 2026-11-16T11:49:38+05:00"
---
![](https://www.youtube.com/watch?v=KAq7MwkoFR8)

Бесплатный первый шаг по Linux: https://prostodevops.ru/l/yt-vzlom  
  
DevOps буткемп: https://prostodevops.ru/l/yt-vzlom-butkemp  
Диагностика по девопсу: https://prostodevops.ru/l/youtube-diagnostika-vzlom  
  
Как на самом деле взламывают Linux-серверы. И смотрим, что изменили нейросети в 2025 и 2026 годах.  
  
Наш Telegram: https://t.me/devops\_prosto  
  
Таймкоды:  
0:00 948 путей к root  
1:26 Зачем это девопсу  
3:21 Ядро и пространство пользователя  
4:07 Пользователи и права на файлы  
5:44 sudo и SUID  
6:49 Namespaces, cgroups, seccomp и контейнеры  
7:31 SELinux и AppArmor  
8:00 Защита памяти: ASLR, NX, Secure Boot  
9:09 Из чего состоит атака  
10:01 Сканеры и боты  
12:26 Пароли, ключи и ошибки настройки  
15:38 Повышение привилегий  
19:19 Нейросети ищут дыры в ядре  
20:33 Vghost и удалённый root от Anthropic  
21:36 948 ошибок от OpenAI  
22:09 Почему это не так страшно  
24:08 Ключи, cron, руткиты  
24:40 Движение по инфраструктуре  
25:58 Главная причина взломов  
  
#linux #devops #security

## Transcript

### 948 путей к root

**0:00** · On November 4th, OpenAI released a report. Their neural network found 948 bugs in the Linux kernel in one run that allow a regular user to become root.

**0:11** · The run cost approximately 1.2 million dollars.

**0:15** · A week earlier, Anthropic showed how their model created a remote Linux kernel exploit without requiring a login or password.

**0:21** · And in October, the Chinese laboratory Tencent used AI to find a hole that, in certain configurations, allows escaping from a virtual machine to the host.

**0:31** · Is that the end for Linux, and all that's left for people is to watch?

**0:35** · Let's look into it. But for now, let's move to your server. It runs a website, a database, and a couple of services. At night, the CPU hit 100%and stayed there . But in the morning, you log into the server, open top, and everything is calm . The processor is resting. You log out , check the graph, and it's back to 100 %. The server has been hacked. The question is—how? Did a neural network find a genius exploit in the kernel, or is it more mundane? That is what today's video is about.

**1:03** · What security mechanisms exist in Linux , how an attack develops step by step, and what usually turns out to be the cause.

**1:10** · We will also talk about what neural networks have actually changed.

**1:14** · And this is the Just DevOps channel. If you haven't subscribed to our Telegram yet, definitely check it out. There we write about the market, DevOps, and technology. The link is in the description.

### Зачем это девопсу

**1:27** · We'll start with why all of this is necessary, for example, if you've decided to become a DevOps engineer.

**1:32** · After all, a company likely has a security officer, but it's the DevOps engineer who sets up, configures, and updates servers; opens ports; and manages keys.

**1:42** · And when something suddenly happens to a server, the first person they come to is the DevOps engineer. Consequently, defending a server without understanding how it's being broken means simply performing a set of actions whose meaning you don't grasp. You closed a port, you set up fail2ban. What exactly that protects is unclear.

**2:04** · Just as it is unclear how to balance risk and speed, and so on and so forth.

**2:08** · Plus, they love asking about this in interviews. What is SUID and why is it dangerous? How does sudo differ from su ? What do you do if there's a strange process on the server?

**2:18** · And the most important thing is that all these questions didn't come out of nowhere; they are dictated by real practice. And if words like SUID, sudo, or 600 permissions still sound confusing , that is absolutely normal. And it's very easy to fix, because you can start today. DevOps is actually one of the most interesting areas in IT, because everything passes through you—from servers to production deployment. And to get there, we created the DevOps Boot Camp.

**2:45** · This is a path from Linux to Kubernetes and monitoring, where everything is laid out in order.

**2:50** · Hands-on practice in the browser for every step. No need to set up your own infrastructure. And the very first step on Linux is absolutely free.

**2:58** · In it, you'll learn the basics, understand how to identify the user you're working as, what the system is in general, what kernel version it has, and so on.

**3:07** · And most importantly, this is exactly where an admin, a DevOps engineer, and some hacker—the kind we're talking about today—all start. All you need is registration. The link is in the description. Click through and dive into Linux.

### Ядро и пространство пользователя

**3:21** · Okay, let's move on. But before breaking something, you need to see exactly what it is we are breaking. Linux is divided into two parts. There is the kernel, which manages the hardware—memory, disks , network, and processes.

**3:33** · And everything else, like Nginx, a database, or your bash, lives in user space.

**3:39** · And everything located in user space does not access hardware directly. Right ?

**3:44** · So, if a program needs to read a file or open a connection, it requests this from the kernel via a system call.

**3:52** · And the kernel then decides whether it's allowed or not. From this comes the rule : whoever controls the kernel controls the entire system.

**4:00** · And that is why, for our dear hackers, a bug in the kernel is the most valuable prize, and we will return to this later .

### Пользователи и права на файлы

**4:07** · Now let's talk about security mechanisms . The first of these is users. Each process runs as a specific user, and this user has a number—the UID.

**4:18** · Let's take Nginx or a website, which usually run as the www-data user, while root has a number equal to zero.

**4:26** · For the kernel, root is simply denoted by UID 0, which is allowed to do almost anything.

**4:32** · The next mechanism is file permissions— read, write, and execute—which are assigned separately for the owner, the group, and everyone else.

**4:42** · The/etc/shadow file with password hashes can only be read by root and the shadow group, so hacking a site and hacking a server are not the same thing; if you get in through the site, you are www-data, and you can indeed read the site's files, but you won't be able to access passwords, install software, or see other people's processes.

**5:02** · Accordingly, file permissions are a very important part here, indicated by numbers like 600, 640, and so on.

**5:09** · And at first, it's really easy to get confused by them.

**5:13** · I could spend a long time explaining how they work, how to calculate them, and so on, but instead, let me recommend a place where you can figure them out for yourself.

**5:22** · Our platform has a sandbox with a free challenge on permissions after deployment. The idea is that the release script reset the permissions, and the server started crashing.

**5:31** · Your task will be to restore access so the server can read its files, while outsiders cannot get to the key.

**5:38** · It’s a very simple way to master permissions in practice. The link to the challenge is in the description, and we continue. It often happens that a regular user needs to do something as root, like change a password located in /etc/shadow. There are two mechanisms for this. The first is sudo: you run a command, and sudo checks your config to decide if you're allowed to do it.

### sudo и SUID

**6:01** · The config can be tidy, like when it says a specific user can restart Nginx, but nothing else.

**6:09** · Or it can be messy, like on the screen.

**6:12** · Everything is allowed, without a password. It's very convenient, and incidentally, a hacker will note that convenience later. But there is a second option for doing things as root. This is the SUID bit. It's a file flag that runs a program with the owner's permissions, not those of the user who launched it.

**6:28** · This is how passwd works, for example. A regular user runs it, and it writes to/ etc/shadow as root. And everything works well as long as there is no error in such a program. But if there is an error , it will also be executed as root. And here I will ask you to remember the name pkexec. It’s also an SUID program, and we will need it very soon. In the meantime, let's talk about mechanisms that limit even privileged processes.

### Namespaces, cgroups, seccomp и контейнеры

**6:53** · For example, namespaces, which show a process its own isolated world. It has its own processes, its own network, and its own file system, and the process sees nothing else.

**7:03** · The next mechanism is cgroups, which limit how much CPU and memory a process can consume.

**7:10** · There is also the seccomp mechanism, which filters system calls.

**7:15** · Essentially, you can make it so a process cannot ask the kernel for certain things at all.

**7:20** · And together, what do you think this all creates? That's right, a container.

**7:23** · Essentially, a regular process with a restricted view and limits. And it shares the kernel with the host. This will also come in handy for us. On top of all this, you can add SELinux in the Red Hat family or AppArmor in Ubuntu.

### SELinux и AppArmor

**7:37** · These are mandatory access control policies. Take Nginx as an example. You can set it up so it can read/var/www, but cannot execute a shell. And the policy applies even if the process is running as root. Many people turn these policies off first thing because they get in the way. But they don't just bother you; they also hinder anyone attempting to gain access to the server .

### Защита памяти: ASLR, NX, Secure Boot

**8:00** · And then, on top of all that, we add the final layer of protection: memory security. Most critical kernel vulnerabilities are related to memory handling errors. A program writes where it shouldn't, or reads data that has already been freed. There are several mechanisms to protect against this as well. For instance, ASLR, which places the program in random memory locations at every launch so it can't be easily reconstructed. KASLR does the exact same thing for the kernel. Or, for example, the NX mechanism, which forbids executing code from data storage areas.

**8:34** · And the widely loved Secure Boot checks the signature of the bootloader and the kernel itself during startup.

**8:39** · Now, hacking requires more than just finding a bug; you also have to locate memory addresses and bypass restrictions .

**8:46** · This doesn't make hacking impossible, but it makes it significantly more expensive. And the keyword here is precisely "expensive." That is exactly why neural networks are hitting hard.

**8:57** · And yes, we can see that there are a great many protection mechanisms. Yet, servers are still being hacked every single day. How? Most often, without breaking any of these mechanisms at all .

### Из чего состоит атака

**9:09** · Almost every server attack follows one of a few common chains. Security experts visualize them in different ways. There is the Lockheed Martin Kill Chain model , the MITRE ATT&amp;CK framework, but the essence is the same. It all starts with reconnaissance. That is, finding a server and understanding what it's running. The second stage is the entry point. Getting inside as at least some type of user. Next is privilege escalation. Going from that user to becoming root. The next stage is persistence. Staying in, even if the server is rebooted or passwords are changed. And lateral movement.

**9:37** · Moving from this server to the neighboring ones . And finally, the goal. That is, the reason everything was started in the first place. The key point here is that a hacker doesn't need to be a genius or pass every link in a special way.

**9:50** · Each link is dealt with separately. And for each one, they choose the cheapest method. Now we will go through these links in order on our server.

### Сканеры и боты

**10:02** · How does it all start? Well, simply put , with you. Because no one specifically chooses your server in particular.

**10:09** · Scanners just roam the internet, scanning everything in sight.

**10:13** · For example, the author of the Masscan tool said that with a good connection, his scanner covers all IPv4 addresses in under 6 minutes.

**10:21** · And search engines like Shodan or Censys scan constantly and sell their search results. For instance, you can buy a list of all servers with Redis running without a password. And that is why, soon after a server gets a public address, activity starts appearing in the logs. SSH password brute-forcing, requests to wp-login.php, even though you don't have WordPress. Attempts to download .env or git config files, because they might contain passwords. We analyzed these logs in detail in our video about Linux server security.

**10:50** · That fresh server attracted fans from the very first hours, and they weren't humans, but bots trying every method to gain access to the server.

**11:00** · Moreover, the scanner doesn't just look at whether a port is open, for example.

**11:04** · It asks the service what it is and what version it's running. And the services actually reply. SSH introduces itself immediately upon connection. Nginx writes its version in the response header. Next, the version is checked against a database of known vulnerabilities. And if the version matches, the server is automatically added to the list for the next stage, without any human involvement.

**11:25** · In our specific case, the reconnaissance revealed the most important thing: ports 80 and 443 are open, a website is running on them, and the page code shows an outdated version of the engine and a plugin.

**11:36** · That is more than enough.

**11:41** · Now, the main question: how do they get inside?

**11:43** · There are some good statistics on this.

**11:46** · Twice a year, Google releases a Threat Horizons report on how its clients ' cloud machines are hacked.

**11:51** · In the first half of 2025, almost half of the cases, or 47%, were due to weak passwords or their complete absence.

**12:00** · Another 30%were caused by misconfigurations. Together, this accounted for over three-quarters of the cases. Meaning no one "hacked" anything in the cinematic sense; they simply walked right in. In the second half of the year, the picture shifted. Software vulnerability exploitation took first place for the first time. It reached 44.5%, while password-related issues dropped to 21%. And this is another important point that we will touch upon in the future. But for now, let’s go through the methods. The first method is passwords and keys. Bots cycle through pairs like admin-admin, root-12345.

### Пароли, ключи и ошибки настройки

**12:35** · The server password matches a password from a forum leaked five years ago, and so on.

**12:39** · There are countless cases. Or, for example, consider all the situations where a private key ends up in a public repository, a Docker image, or CI logs.

**12:48** · And public repositories are constantly scanned by bots looking for those very keys.

**12:53** · Let's move on. And here we have configuration errors. For example, the Docker API on port 2375 is open to the internet without encryption.

**13:01** · And anyone who can talk to this API can launch containers, mount the host file system, and gain root access on that host without a single vulnerability— just by using standard features.

**13:13** · Or, from the same category, Redis without a password on all interfaces, or a control panel with a default password . The next option is vulnerabilities in internet-facing services. The most high-profile example occurred in December 2021. It’s Log4Shell. It was enough for a Java application to log a specific type of string, and it would automatically download and execute someone else's code. And that string could be inserted anywhere, from a username to a request header. Or a regression. The year 2024.

**13:40** · The company Qualys found a signal handling race condition in OpenSSH. On Linux with glibc, it theoretically grants root access without a password. In practice, at their lab, it took hours of attempts .

**13:55** · But the most interesting part is that this same bug was fixed back in 2006, and it returned in 2020 along with a code patch.

**14:03** · And that’s not all. Let’s take the next variant. It is called a supply chain attack. This is when they don’t hack you , but rather what you install. The best example, by the way, also happened in 2024 with XZ.

**14:16** · A person named Jia Tan spent a couple of years making useful edits to the XZ compression library, gained trust, became one of the maintainers, and then inserted a backdoor into new versions.

**14:28** · And on some distributions, SSHD would pull in this library.

**14:33** · The owner of the right key could execute a command on the server even before the password check.

**14:38** · Andres Freund, a PostgreSQL developer, found it.

**14:43** · He noticed that SSH login had become about half a second slower, and SSHD was using too much CPU.

**14:50** · He started investigating and found that very backdoor.

**14:53** · The infected versions only managed to get into test and rapidly updating builds, while stable distributions were saved by their slowness. As for our specific server, it was broken into using an old site plugin. It had a vulnerability with a public description . Through it, the attacker executes a command as the site, and the first thing they do is leave a web shell. It’s a small file in the site's directory through which commands can be sent via regular requests. And now the attacker has a shell on the server. And the only thing saving us for now is that they aren’t root.

**15:26** · They can't read passwords, they can't install services, and while you could run a miner, it would be killed the moment someone looks at top, but the goal is to stay for a long time.

**15:35** · They need root.

### Повышение привилегий

**15:38** · And this act of becoming root from a regular user is called privilege escalation. To do this, the attacker first looks around: what kernel, what version of sudo, what programs have the suid bit, what cron is running, and what files are writable.

**15:55** · There are public scripts for this that collect all of this into a readable report in a few seconds, maybe a minute .

**16:01** · These are also used by pentesters, that is, people hired to test security. And from here, we have two paths.

**16:07** · The first is sudo configured without a password for any action, or a script that cron runs as root every 5 minutes.

**16:15** · Anyone can write to that script.

**16:18** · Or a SUID program that knows how to launch other programs.

**16:21** · There is even a public directory called GTFOBins. It lists standard programs that will elevate you to root if they were granted extra privileges.

**16:31** · And for instance, when performing security audits, security experts use exactly this directory.

**16:36** · Moving on to the second path. These are code bugs in programs running with root privileges, in SUID programs, in sudo, in system libraries, and in the kernel itself. And the story here is much more interesting. Let’s travel back to 2016 to Dirty COW. A bug in the kernel allowed writing to a file that was otherwise read-only to you. For example , to the system file containing users.

**16:57** · And it existed in the kernel for about 9 years. It was actually discovered simply because hackers had already started using it. Or let’s move to the year twenty-two. PwnKit: Qualys, whom I already mentioned, found a bug in pkexec , that very SUID program present in almost every distribution.

**17:15** · The bug had been there since the very first version in 2009, that is, for over 12 years.

**17:20** · Any user could become root. Let’s go further. March of the same twenty-second year. Dirty Pipe.

**17:27** · Max Kellermann was investigating why their log files were getting corrupted at work, but dug down to a kernel bug that allowed writing to other read-only files.

**17:36** · So, the vulnerability was found thanks to a complaint about broken archives.

**17:40** · And, of course, CVE-2024-1086 in Netfilter/nftables.

**17:45** · This is part of the firewall inside the kernel. A "use-after-free" type bug.

**17:50** · This term, by the way, we will encounter again.

**17:52** · The point here is that a program frees a piece of memory but then continues to use it.

**17:57** · And if an attacker manages to inject their own data there, the kernel ends up working with that.

**18:03** · A public exploit worked on a very wide range of kernels from 5.14 to 6.6.

**18:10** · And the US cybersecurity agency CISA added it to the list of vulnerabilities used in real attacks, and later noted that it was being used by ransomware.

**18:19** · And a very recent example from sudo itself. In the summer of 2025, Rich Mirch from Stratoscale found a bug in the chroot option, which appeared in sudo in twenty-three. Through it, a local user could become root, even if they weren't in the sudoers configuration at all. And in the fall, CISA added it to that same list of exploited vulnerabilities. And here an important pattern emerges. Bugs exist and live for years. And even when they are found, you need to update the kernel . And that is not so simple because it requires a reboot.

**18:50** · And on many servers, old kernels run for years. And specifically in our case, the server has one that hasn't been updated since twenty-one. And, accordingly, what happens? PwnKit worked on the first try . The attacker became root. And here we must pay attention. Almost all the bugs on this list were found by humans. They read the code and investigated the anomalies. Sometimes for a very long time, even years. And in 2025, that began to change.

### Нейросети ищут дыры в ядре

**19:21** · This is where we finally reach neural networks. Let's recall the 948 bugs from the beginning of the video. We need to understand where they came from and how much we should fear them. May 2025.

**19:32** · Researcher Sean Healon gave OpenAI's O3 model the KSMBD source code.

**19:37** · It’s an SMB file-sharing server, built directly into the kernel.

**19:42** · And he asked it to find vulnerabilities without agents or tools, just via API.

**19:47** · The model found a previously unknown bug in the session logout process. It was assigned the number CVE-2025-37899.

**19:58** · And the most interesting thing is that the bug wasn't found in every run, mixed with false positives, but it was found nonetheless.

**20:04** · Let's move to April of '26. The company Tioeri reported a bug in the kernel's cryptographic interface. Through it, an ordinary user could swap a copy of files in memory. For example, a copy, and then the program would run with the swap and root privileges.

**20:21** · Kernels from 4.14 in 2017 to the fresh 6.19 are affected, and the news wrote that AI helped find the bug.

**20:30** · The year '26 is actually very rich in such news. Moving to October, we have two stories here.

### Vghost и удалённый root от Anthropic

**20:36** · Tencent Lab used its multi-agent system to find V-Ghost.

**20:41** · It’s a bug in V-Host, the part of the kernel that accelerates network and disks for virtual machines. Kernels from 4.11 to 7.2 are affected. Locally it grants root, and in some virtualization configurations, it allows jumping from the guest machine to the host. And for the cloud, this is the worst-case scenario possible. The second story came from Anthropic. Their unreleased research model analyzed a Use-After-Free bug in TCP processing. The bug had been in the kernel since version 4.4.

**21:09** · The model assembled a remote root exploit from it. In the lab, a server with MP TCP enabled was hacked over the network without a login or password.

**21:20** · From the first memory leak to executing commands as root, it took about 53 minutes.

**21:25** · There is good news here.

**21:27** · MP TCP is disabled by default, and there are no known cases of such attacks in the wild.

**21:31** · The bad news—as of October 30, Ubuntu and Red Hat still didn't have patched kernels. And finally, November. OpenAI.

### 948 ошибок от OpenAI

**21:39** · Their unreleased model marked 2,308 suspicious spots in one kernel run, and 1,724 were confirmed in practice.

**21:48** · And after removing duplicates, 948 distinct bugs remained, and for each, there is a working path to root. All this cost about 1.2 million dollars.

**22:00** · That’s roughly 1,300 dollars per bug.

**22:03** · And just for comparison, at the Pwn2Own contest, they paid 20,000 for a single Linux privilege escalation. And now, the twist. Look carefully at one word in the report. Local. All 948 only work if you are already inside, and none of them would have helped our hacker get onto the server. Access is still gained through passwords, settings, and vulnerabilities in services. Neural networks have only struck one link in the chain—privilege escalation. But they struck that link very hard.

### Почему это не так страшно

**22:30** · And this, of course, changes a lot, because finding a kernel bug used to mean months of work for a highly skilled specialist.

**22:37** · Now, it simply requires a budget. And if we consider memory protection, which makes hacking more expensive, neural networks have hit that very cost factor . And all of this has become significantly cheaper. But at the same time, this tool certainly works both ways.

**22:52** · OpenAI sent reports and ready-made patches to kernel developers. Defenders are receiving the very same models. The problem lies elsewhere—the number of people accepting these patches hasn't increased.

**23:04** · Since February 2024, the kernel has been issuing its own CVE numbers, with over 4,000 issued in 2024, and in 2025, it ranked first in the world for the number of CVEs issued.

**23:16** · And there is a downside, because maintainers are being flooded with junk reports that neural networks compose instead of humans.

**23:23** · The Curl project closed its vulnerability rewards program in January 2026. According to the author, by mid- 2025, about one-fifth of the submissions were such junk. However, hackers aren't standing on the sidelines either.

**23:36** · In November 2025, Google described several pieces of malware that access a language model while running.

**23:43** · One of them has already been used in a real-world attack. It asked the model to generate commands for data collection on the infected machine. For now, these are certainly more like experiments than a mass phenomenon, but the direction is very clear. The bottom line is simple: holes are being found more and faster, but fixes are also appearing more quickly.

**24:01** · But they don't install themselves on servers, so the risk has shifted to the gap between "fixed in the kernel" and " updated on our end."

### Ключи, cron, руткиты

**24:08** · And we return to our server. The hacker has obtained root access. What happens next?

**24:16** · First, they ensure their return, adding their key to root's authorized\_keys, adding a cron job that downloads and restarts their program every 10 minutes , and registering a systemd service with an innocent-looking system name.

**24:29** · Those who are more serious install a rootkit. This is a set of replacement programs and libraries after which commands like ps, top, or ls simply won't show the hacker's files and processes.

**24:38** · In other words, they are literally invisible in the system. And then, movement across the infrastructure occurs, because there is a lot of interesting data on the server. Private keys that allow the admin to access neighboring servers, known\_hosts files with lists of who goes where, command history where someone once typed a password directly into the line, cloud keys, kubectl configs, .env files with passwords, and CI tokens. Thus, one server easily turns into the entire infrastructure. And most importantly, that is the goal. For Linux servers, it's usually a miner, because it’s our CPU, but the profit goes to the miners.

### Движение по инфраструктуре

**25:11** · Next is reselling the bandwidth for someone else's traffic. Then there are botnets used for DDoS attacks. There is ransomware that encrypts servers for ransom, and data theft. Of all these, a miner is probably the best-case scenario because it's at least visible on charts . Now, let’s move on to the most important part. I didn't make our server story up.

**25:31** · It's almost identical to what researchers at Aqua Security uncovered in 2024.

**25:37** · This malware accessed systems through vulnerabilities and misconfigurations, gained root access, installed a rootkit , swapped system utilities, mined crypto , and sold the bandwidth.

**25:47** · And as soon as someone logged into the server, it would go silent, only to reactivate once the server was empty.

**25:53** · Aqua estimated that over about 3.5 years , it infected several thousand machines .

### Главная причина взломов

**25:59** · To sum it up, the reasons are almost always the same: weak passwords and keys , misconfigurations that leave things exposed, and unpatched software despite available fixes.

**26:10** · New AI-driven exploits are real, but for an average server, the main risk is something else entirely.

**26:16** · It’s holes that were patched six months ago or more, which were never updated on that specific server.

**26:22** · So, essentially, update speed is what determines security today. When a new security patch comes out, you must install it, or it will come back to haunt you later. The moral is very simple. Don't forget to keep up with your updates. And with that, the video has come to an end. Thanks to everyone for watching. Like the video, leave a comment, and join our Telegram channel via the QR code on screen or the link in the description. Thanks to everyone for watching. Bye-bye, everyone.