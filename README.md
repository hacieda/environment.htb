# environment.htb

PHP 8.2.28 
Laravel 11.30.0

```
Hexada@hexada ~/pentest-env/vrm/environment.htb$ nmap -sC -sV -p- -T5 --max-rate 10000 environment.htb                                                     130 ↵  
Starting Nmap 7.97 ( https://nmap.org ) at 2025-08-29 20:03 +0300
Warning: 10.10.11.67 giving up on port because retransmission cap hit (2).
Nmap scan report for environment.htb (10.10.11.67)
Host is up (0.072s latency).
Not shown: 42395 closed tcp ports (conn-refused), 23138 filtered tcp ports (no-response)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.2p1 Debian 2+deb12u5 (protocol 2.0)
| ssh-hostkey: 
|   256 5c:02:33:95:ef:44:e2:80:cd:3a:96:02:23:f1:92:64 (ECDSA)
|_  256 1f:3d:c2:19:55:28:a1:77:59:51:48:10:c4:4b:74:ab (ED25519)
80/tcp open  http    nginx 1.22.1
|_http-server-header: nginx/1.22.1
|_http-title: Save the Environment | environment.htb
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 681.65 seconds
```

```
Hexada@hexada ~/pentest-env/vrm/environment.htb$ ffuf -u http://environment.htb/FUZZ -w /home/Hexada/pentest-env/pentesting-wordlists/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt -e .php,.html,.js,.json,.txt,.csv,.bak,.old,.zip,.tar,.gz,.env,.log,.conf -ic -t 100 -ic -fs 153  

        /'___\  /'___\           /'___\       
       /\ \__/ /\ \__/  __  __  /\ \__/       
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\      
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/      
         \ \_\   \ \_\  \ \____/  \ \_\       
          \/_/    \/_/   \/___/    \/_/       

       v2.1.0
________________________________________________

 :: Method           : GET
 :: URL              : http://environment.htb/FUZZ
 :: Wordlist         : FUZZ: /home/Hexada/pentest-env/pentesting-wordlists/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt
 :: Extensions       : .php .html .js .json .txt .csv .bak .old .zip .tar .gz .env .log .conf 
 :: Follow redirects : false
 :: Calibration      : false
 :: Timeout          : 10
 :: Threads          : 100
 :: Matcher          : Response status: 200-299,301,302,307,401,403,405,500
 :: Filter           : Response size: 153
________________________________________________

                        [Status: 200, Size: 4602, Words: 965, Lines: 88, Duration: 360ms]
index.php               [Status: 200, Size: 4602, Words: 965, Lines: 88, Duration: 421ms]
login                   [Status: 200, Size: 2391, Words: 532, Lines: 55, Duration: 374ms]
upload                  [Status: 405, Size: 244865, Words: 46159, Lines: 2576, Duration: 1436ms]
storage                 [Status: 301, Size: 169, Words: 5, Lines: 8, Duration: 308ms]
up                      [Status: 200, Size: 2126, Words: 745, Lines: 51, Duration: 904ms]
logout                  [Status: 302, Size: 358, Words: 60, Lines: 12, Duration: 1042ms]
vendor                  [Status: 301, Size: 169, Words: 5, Lines: 8, Duration: 250ms]
robots.txt              [Status: 200, Size: 24, Words: 2, Lines: 3, Duration: 259ms]
build                   [Status: 301, Size: 169, Words: 5, Lines: 8, Duration: 325ms]
mailing                 [Status: 405, Size: 244867, Words: 46159, Lines: 2576, Duration: 1436ms]
```
