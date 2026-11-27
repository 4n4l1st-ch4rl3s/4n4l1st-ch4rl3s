<h1 align="center">
  <code>root@ch4rl3s:~# whoami</code>
</h1>

<p align="center">
  <a href="https://github.com/4n4l1st-ch4rl3s">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00FF41&center=true&vCenter=true&width=600&lines=CTF+player+%7C+flag%7Bh4ck_th3_pl4n3t%7D;Penetration+Tester+%E2%80%94+I+break+things+(legally);SOC+Analyst+%E2%80%94+I+read+logs+so+you+don't+have+to;Odoo+Dev+%E2%80%94+yes%2C+hackers+write+ERP+too;sudo+make+me+a+sandwich" alt="typing intro" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=4n4l1st-ch4rl3s&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" />
  <img src="https://img.shields.io/github/followers/4n4l1st-ch4rl3s?label=Followers&style=social" alt="followers" />
</p>

<p align="center">
  <a href="https://x.com/CharlesKoome6"><img src="https://img.shields.io/twitter/follow/CharlesKoome6?label=Follow%20%40CharlesKoome6&style=social" alt="X" /></a>
  <a href="https://www.linkedin.com/in/charles-koome-3b30851a4/"><img src="https://img.shields.io/badge/-LinkedIn-blue?style=flat&logo=Linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://blog.charleskoome.com"><img src="https://img.shields.io/badge/-blog-000?style=flat&logo=hashnode&logoColor=white" alt="Blog"/></a>
</p>

---

## 🙋‍♂️ `cat /etc/about_me`

```bash
ch4rl3s@kali:~$ cat about_me.json
{
  "handle":      "4n4l1st-ch4rl3s",
  "aka":         "CK",
  "role":        ["CTF Player", "Pentester", "SOC Analyst", "Odoo Custom Apps Dev"],
  "currently":   "grinding OffSec — Try Harder™ mode: ON",
  "toolbox":     ["nmap", "burp", "wazuh", "ghidra", "python", "c", "odoo"],
  "hobbies":     ["popping HTB boxes", "dissecting phishing kits", "reading CVEs before breakfast"],
  "reach_me":    "ckoome55@gmail.com",
  "fun_fact":    "Giggity",
  "uptime":      "caffeine-dependent"
}

ch4rl3s@kali:~$ sudo rm -rf /bugs
[sudo] password for ch4rl3s: ********
rm: cannot remove '/bugs': there are always more bugs 🐛
```

> ⚠️ Everything here is for educational & authorized testing only. Hack the planet, not your neighbours.

---

## 🛰️ `nmap -sV -p- ch4rl3s`

```console
Starting Nmap 7.95 ( https://nmap.org ) against ch4rl3s
Nmap scan report for ch4rl3s (127.0.0.1)  # there's no place like it
Host is up (0.0001s latency, 3 coffees deep).

PORT      STATE     SERVICE        VERSION
22/tcp    open      ssh            Linux enjoyer, btw
80/tcp    open      http           Burp Suite intercepting your vibes
443/tcp   open      https          phishing kits behind Cloudflare? already dissected
1337/tcp  open      ctf            flag hunter, writeups → blog.charleskoome.com
1514/tcp  filtered  wazuh          reading your logs at 3 AM
5555/tcp  open      adb            android_wipe: auth? what auth?
8069/tcp  open      odoo           custom modules + caught a cryptominer hiding in one
31337/tcp open      elite          web-hacking-toolkit loaded, safety off

OS details: Arch-brained, Kali-armed
Service Info: Host: ch4rl3s; Mood: root

Nmap done: 1 IP address (1 host up) scanned — 0 vulnerabilities found (that I'll admit to)
```

---

## 🧪 `ls ~/lab --sort=dangerous`

| 🧨 Project | 💬 What it does |
|---|---|
| [**android_wipe**](https://github.com/4n4l1st-ch4rl3s/android_wipe) | Android data wipe that skips the auth prompt. The lock screen is merely a suggestion. |
| [**web-hacking-toolkit**](https://github.com/4n4l1st-ch4rl3s/web-hacking-toolkit) | Multi-platform web hacking toolkit. One clone, many payloads. |
| [**odoo18_import_accounting_data_scripts**](https://github.com/4n4l1st-ch4rl3s/odoo18_import_accounting_data_scripts) | Bulk-imports accounting data into Odoo 18, so the finance team stops copy-pasting from Excel. |
| [**mines_custom_modules**](https://github.com/4n4l1st-ch4rl3s/mines_custom_modules) | Custom Odoo modules. ERP, but built by someone who knows where the bodies (and SQLi) are buried. |
| [**bash_deploy**](https://github.com/4n4l1st-ch4rl3s/bash_deploy) | Turns bash scripts into versioned binaries. Never write `./script.sh` or another alias again. |
| [**printf**](https://github.com/4n4l1st-ch4rl3s/printf) | Rebuilt `printf` from scratch in C. Format strings: now personally understood (and exploitable). |

---|---|
| [**kill_flutter**](https://github.com/4n4l1st-ch4rl3s/kill_flutter) | Flutter SSL pinning bypass for Android & iOS. Any version, no pattern DB, no mercy. |
| [**CVE-2026-0073**](https://github.com/4n4l1st-ch4rl3s/CVE-2026-0073) | Android ADB TLS auth bypass. mDNS scanner finds wireless debugging ports, then hands you a PTY shell. |
| [**exploitarium**](https://github.com/4n4l1st-ch4rl3s/exploitarium) | Public exploit PoCs & vuln writeups. Unreported at time of posting. Grab the CVE, lulz. |
| [**deepbug**](https://github.com/4n4l1st-ch4rl3s/deepbug) | Yet another recon tool, because the other 999 weren't mine. |
| [**odoo-paas**](https://github.com/4n4l1st-ch4rl3s/odoo-paas) | Odoo as a service. Proof that hackers can ship production too. |
| [**pennywiseai-tracker**](https://github.com/4n4l1st-ch4rl3s/pennywiseai-tracker) | Reads bank SMS, builds your budget with on-device AI. Zero cloud, zero snitching. |

---

## 📝 `tail -f /var/log/blog`

Writeups and threat research live at **[blog.charleskoome.com](https://blog.charleskoome.com)**:

```console
[htb]   Active · Administrator · Arctic · Breach · Buff · Lock · VulnEscape   → rooted & documented
[dfir]  Odoo server actions abused to drop an XMRig cryptominer            → caught red-handed
[intel] Phishing campaign hiding behind Azure + Cloudflare                 → kit dissected
[intel] LinkedIn phishing analysis 2026                                    → IOCs extracted
```

<p align="left">
  <a href="https://blog.charleskoome.com/posts/"><img src="https://img.shields.io/badge/read_the_writeups-blog.charleskoome.com-00FF41?style=for-the-badge&labelColor=000" alt="Read the writeups" /></a>
</p>

---

## 🧰 `apt list --installed | grep -i arsenal`

<p align="left">
  <img src="https://img.shields.io/badge/Kali-268BEE?style=for-the-badge&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Arch-1793D1?style=for-the-badge&logo=archlinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" />
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" />
  <img src="https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white" />
  <img src="https://img.shields.io/badge/Hack_The_Box-111927?style=for-the-badge&logo=hackthebox&logoColor=9FEF00" />
  <img src="https://img.shields.io/badge/Ghidra-D50000?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/Wazuh-3595F9?style=for-the-badge&logo=wazuh&logoColor=white" />
  <img src="https://img.shields.io/badge/Odoo-714B67?style=for-the-badge&logo=odoo&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

---

## 📊 `htop --user=ch4rl3s`

<!-- <p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=4n4l1st-ch4rl3s&show_icons=true&theme=radical" alt="4n4l1st-ch4rl3s" />
</p> -->

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=4n4l1st-ch4rl3s&theme=radical" alt="4n4l1st-ch4rl3s" />
</p>

<!-- <p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=4n4l1st-ch4rl3s&show_icons=true&locale=en&layout=compact&theme=radical" alt="4n4l1st-ch4rl3s" />
</p> -->

---

## 🏆 `cat /var/log/achievements.log`

<!-- - 🏆 [Mozilla AI] - [1st Position] -->
<!-- - 🏆 [Blue Economy] - [1st Position] -->
- `[+] ACHIEVEMENT UNLOCKED` 🥇 **Cybersecurity competition — 1st place** (gg ez, no re)
<!-- - 🏆 [Game Jam] - [1st Position] -->

---

## 📡 `nc -lvnp 4444` — open a connection

<p align="center">
  <a href="https://x.com/CharlesKoome6/"><img src="https://img.shields.io/twitter/follow/CharlesKoome6?label=Twitter&style=social" alt="Twitter"></a>
  <a href="https://www.linkedin.com/in/charles-koome-3b30851a4/"><img src="https://img.shields.io/badge/-LinkedIn-blue?style=flat&logo=Linkedin&logoColor=white" alt="LinkedIn"></a>
  <!-- <a href="https://kaggle.com/4n4l1st-ch4rl3s"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white" alt="Kaggle"></a> -->
 <a href="https://github.com/4n4l1st-ch4rl3s"><img src="https://img.shields.io/github/followers/4n4l1st-ch4rl3s?label=Follow&style=social" alt="GitHub"></a>
</p>

---

## 🎲 `fortune | cowsay`

<p align="center">
  <img src="https://readme-jokes.vercel.app/api" alt="Jokes Card" />
</p>

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical" alt="Quotes Card" />
</p>

---

<p align="center">
  <code>ch4rl3s@kali:~$ exit</code><br/>
  <sub>Connection closed by foreign host. Don't forget to ⭐ the repos on your way out.</sub>
</p>
