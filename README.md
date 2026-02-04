# Домашнее задание к занятию «Защита сети»
Для выполнения работы были использованы 3 виртуальных машины: Debian 12 с адресом 192.168.0.109 играла роль защищаемого хоста, Ubuntu-Server 22.04.5 с адресом 192.168.0.114 играла роль злоумышленника, Ubuntu-Server 22.04.5 с адресом 192.168.0.115 - незащищённый узел жертва для демонстрации успешности работы хакерских утилит.
## Задание 1

Сканирование портов:
```
root@blk:/home/tankist# nmap -sA 192.168.0.109
Starting Nmap 7.80 ( https://nmap.org ) at 2026-02-03 21:15 UTC
Nmap scan report for 192.168.0.109
Host is up (0.0010s latency).
All 1000 scanned ports on 192.168.0.109 are unfiltered
MAC Address: 08:00:27:F9:8F:99 (Oracle VirtualBox virtual NIC)
Nmap done: 1 IP address (1 host up) scanned in 0.24 seconds

root@blk:/home/tankist# nmap -sT 192.168.0.109
Starting Nmap 7.80 ( https://nmap.org ) at 2026-02-03 21:15 UTC
Nmap scan report for 192.168.0.109
Host is up (0.0014s latency).
Not shown: 998 closed ports
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
MAC Address: 08:00:27:F9:8F:99 (Oracle VirtualBox virtual NIC)
Nmap done: 1 IP address (1 host up) scanned in 0.28 seconds

root@blk:/home/tankist# nmap -sS 192.168.0.109
Starting Nmap 7.80 ( https://nmap.org ) at 2026-02-03 21:16 UTC
Nmap scan report for 192.168.0.109
Host is up (0.00035s latency).
Not shown: 998 closed ports
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
MAC Address: 08:00:27:F9:8F:99 (Oracle VirtualBox virtual NIC)
Nmap done: 1 IP address (1 host up) scanned in 0.23 seconds

root@blk:/home/tankist# nmap -sV 192.168.0.109
Starting Nmap 7.80 ( https://nmap.org ) at 2026-02-03 21:16 UTC
Nmap scan report for 192.168.0.109
Host is up (0.00070s latency).
Not shown: 998 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.2p1 Debian 2+deb12u7 (protocol 2.0)
80/tcp open  http    Apache httpd 2.4.62 ((Debian))
MAC Address: 08:00:27:F9:8F:99 (Oracle VirtualBox virtual NIC)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 6.89 seconds
```
Содержание fast.log с демонстрацией подозрительной активности:
```
02/03/2026-21:10:57.050554  [**] [1:2013504:6] ET POLICY GNU/Linux APT User-Agent Outbound likely related to package management [**] [Classification: Not Suspicious Traffic] [Priority: 3] {TCP} 192.168.0.109:48160 -> 146.75.122.132:80
02/03/2026-21:10:57.184538  [**] [1:2013504:6] ET POLICY GNU/Linux APT User-Agent Outbound likely related to package management [**] [Classification: Not Suspicious Traffic] [Priority: 3] {TCP} 192.168.0.109:48168 -> 146.75.122.132:80
02/03/2026-21:10:57.248187  [**] [1:2013504:6] ET POLICY GNU/Linux APT User-Agent Outbound likely related to package management [**] [Classification: Not Suspicious Traffic] [Priority: 3] {TCP} 192.168.0.109:48168 -> 146.75.122.132:80
02/03/2026-21:10:57.451345  [**] [1:2013504:6] ET POLICY GNU/Linux APT User-Agent Outbound likely related to package management [**] [Classification: Not Suspicious Traffic] [Priority: 3] {TCP} 192.168.0.109:48160 -> 146.75.122.132:80
02/03/2026-21:10:57.682605  [**] [1:2013504:6] ET POLICY GNU/Linux APT User-Agent Outbound likely related to package management [**] [Classification: Not Suspicious Traffic] [Priority: 3] {TCP} 192.168.0.109:48160 -> 146.75.122.132:80
02/04/2026-01:15:37.630739  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:33142 -> 192.168.0.109:3306
02/04/2026-01:15:37.685438  [**] [1:2002910:6] ET SCAN Potential VNC Scan 5800-5820 [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:40510 -> 192.168.0.109:5811
02/04/2026-01:15:37.700584  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:49198 -> 192.168.0.109:1433
02/04/2026-01:15:37.703880  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:35986 -> 192.168.0.109:1521
02/04/2026-01:15:37.722123  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:51926 -> 192.168.0.109:5432
02/04/2026-01:16:13.163575  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:61998 -> 192.168.0.109:3306
02/04/2026-01:16:13.166181  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:61998 -> 192.168.0.109:1433
02/04/2026-01:16:13.180605  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:61998 -> 192.168.0.109:5432
02/04/2026-01:16:13.184326  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:61998 -> 192.168.0.109:1521
02/04/2026-01:16:34.763836  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:41230 -> 192.168.0.109:3306
02/04/2026-01:16:34.795209  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:41230 -> 192.168.0.109:1521
02/04/2026-01:16:34.807283  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:41230 -> 192.168.0.109:1433
02/04/2026-01:16:34.823545  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:41230 -> 192.168.0.109:5432
02/04/2026-01:16:41.009809  [**] [1:2009358:6] ET SCAN Nmap Scripting Engine User-Agent Detected (Nmap Scripting Engine) [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40476 -> 192.168.0.109:80
02/04/2026-01:16:41.009809  [**] [1:2024364:4] ET SCAN Possible Nmap User-Agent Observed [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40476 -> 192.168.0.109:80
02/04/2026-01:16:41.010459  [**] [1:2009358:6] ET SCAN Nmap Scripting Engine User-Agent Detected (Nmap Scripting Engine) [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40480 -> 192.168.0.109:80
02/04/2026-01:16:41.010459  [**] [1:2024364:4] ET SCAN Possible Nmap User-Agent Observed [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40480 -> 192.168.0.109:80
02/04/2026-01:16:41.019183  [**] [1:2009358:6] ET SCAN Nmap Scripting Engine User-Agent Detected (Nmap Scripting Engine) [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40506 -> 192.168.0.109:80
02/04/2026-01:16:41.019183  [**] [1:2024364:4] ET SCAN Possible Nmap User-Agent Observed [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40506 -> 192.168.0.109:80
02/04/2026-01:16:41.019779  [**] [1:2009358:6] ET SCAN Nmap Scripting Engine User-Agent Detected (Nmap Scripting Engine) [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40508 -> 192.168.0.109:80
02/04/2026-01:16:41.019779  [**] [1:2024364:4] ET SCAN Possible Nmap User-Agent Observed [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40508 -> 192.168.0.109:80
```
Остальные логи Сурикаты находятся [здесь](files/z1/logs/suricata/).</br>
Fail2ban ничего не записал, так как не было попыток прямого проникновения, только сканирование (fail2ban настроен на блокирование попыток проникновений).
Конфигурационный файл suricata находится [здесь](files/z1/suricata.yaml).

## Задание 2

В [файле со списком пользователей](files/z2/users.txt) и в [файле со списком паролей](files/z2/pass.txt) нарочно были добавлены правильные значения.</br>
Демонстрация атаки на защищённую fail2ban и suricata машину:
```
tankist@blk:~$ sudo hydra -L users.txt -P pass.txt 192.168.0.109 ssh
Hydra v9.2 (c) 2021 by van Hauser/THC & David Maciejak - Please do not use in military or secret service organizations, or for illegal purposes (this is non-binding, these *** ignore laws and ethics anyway).
Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-02-04 10:58:15
[WARNING] Many SSH configurations limit the number of parallel tasks, it is recommended to reduce the tasks: use -t 4
[DATA] max 16 tasks per 1 server, overall 16 tasks, 110 login tries (l:10/p:11), ~7 tries per task
[DATA] attacking ssh://192.168.0.109:22/
[STATUS] 82.00 tries/min, 82 tries in 00:01h, 61 to do in 00:01h, 16 active
[STATUS] 70.50 tries/min, 141 tries in 00:02h, 2 to do in 00:01h, 14 active
1 of 1 target completed, 0 valid password found
[WARNING] Writing restore file because 1 final worker threads did not complete until end.
[ERROR] 1 target did not resolve or could not be connected
[ERROR] 0 target did not complete
Hydra (https://github.com/vanhauser-thc/thc-hydra) finished at 2026-02-04 11:00:32
```
Легальное подключение по ssh к защищаемой машине:
```
tankist@blk:~$ ssh tankist@192.168.0.109
The authenticity of host '192.168.0.109 (192.168.0.109)' can't be established.
ED25519 key fingerprint is SHA256:4Ul85jisYU3Vxm+UlpP8g81ANsb6AbxEhLAdJyt2Z6c.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.0.109' (ED25519) to the list of known hosts.
tankist@192.168.0.109's password:
Linux AlmaGameSergRus 6.1.0-38-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.147-1 (2025-08-02) x86_64
The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.
Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Feb  4 01:36:10 2026 from 192.168.0.101
tankist@AlmaGameSergRus:~$
```
Атака на незащищённую машину:
```
tankist@blk:~$ sudo hydra -L users.txt -P pass.txt 192.168.0.115 ssh
[sudo] password for tankist:
Hydra v9.2 (c) 2021 by van Hauser/THC & David Maciejak - Please do not use in military or secret service organizations, or for illegal purposes (this is non-binding, these *** ignore laws and ethics anyway).
Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-02-04 11:16:31
[WARNING] Many SSH configurations limit the number of parallel tasks, it is recommended to reduce the tasks: use -t 4
[DATA] max 16 tasks per 1 server, overall 16 tasks, 110 login tries (l:10/p:11), ~7 tries per task
[DATA] attacking ssh://192.168.0.115:22/
[22][ssh] host: 192.168.0.115   login: tankist   password: t-34-85
1 of 1 target successfully completed, 1 valid password found
Hydra (https://github.com/vanhauser-thc/thc-hydra) finished at 2026-02-04 11:16:53
```
Лог fail2ban:
```
2026-02-04 00:44:00,998 fail2ban.server         [13636]: INFO    --------------------------------------------------
2026-02-04 00:44:00,998 fail2ban.server         [13636]: INFO    Starting Fail2ban v1.0.2
2026-02-04 00:44:00,999 fail2ban.observer       [13636]: INFO    Observer start...
2026-02-04 00:44:01,010 fail2ban.database       [13636]: INFO    Connected to fail2ban persistent database '/var/lib/fail2ban/fail2ban.sqlite3'
2026-02-04 00:44:01,016 fail2ban.database       [13636]: WARNING New database created. Version '4'
2026-02-04 00:44:01,017 fail2ban.jail           [13636]: INFO    Creating new jail 'sshd'
2026-02-04 00:44:01,580 fail2ban.jail           [13636]: INFO    Jail 'sshd' uses systemd {}
2026-02-04 00:44:01,582 fail2ban.jail           [13636]: INFO    Initiated 'systemd' backend
2026-02-04 00:44:01,583 fail2ban.filter         [13636]: INFO      maxLines: 1
2026-02-04 00:44:01,603 fail2ban.filtersystemd  [13636]: INFO    [sshd] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 00:44:01,603 fail2ban.filter         [13636]: INFO      maxRetry: 4
2026-02-04 00:44:01,603 fail2ban.filter         [13636]: INFO      findtime: 30
2026-02-04 00:44:01,603 fail2ban.actions        [13636]: INFO      banTime: 60
2026-02-04 00:44:01,604 fail2ban.filter         [13636]: INFO      encoding: UTF-8
2026-02-04 00:44:01,604 fail2ban.jail           [13636]: INFO    Creating new jail 'ssh'
2026-02-04 00:44:01,604 fail2ban.jail           [13636]: INFO    Jail 'ssh' uses systemd {}
2026-02-04 00:44:01,605 fail2ban.jail           [13636]: INFO    Initiated 'systemd' backend
2026-02-04 00:44:01,606 fail2ban.filter         [13636]: INFO      maxLines: 1
2026-02-04 00:44:01,607 fail2ban.filtersystemd  [13636]: INFO    [ssh] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 00:44:01,608 fail2ban.filter         [13636]: INFO      maxRetry: 4
2026-02-04 00:44:01,608 fail2ban.filter         [13636]: INFO      findtime: 30
2026-02-04 00:44:01,608 fail2ban.actions        [13636]: INFO      banTime: 60
2026-02-04 00:44:01,608 fail2ban.filter         [13636]: INFO      encoding: UTF-8
2026-02-04 00:44:01,610 fail2ban.jail           [13636]: INFO    Jail 'sshd' started
2026-02-04 00:44:01,613 fail2ban.jail           [13636]: INFO    Jail 'ssh' started
2026-02-04 00:44:01,718 fail2ban.filtersystemd  [13636]: INFO    [ssh] Jail is in operation now (process new journal entries)
2026-02-04 00:44:01,719 fail2ban.filtersystemd  [13636]: INFO    [sshd] Jail is in operation now (process new journal entries)
2026-02-04 00:46:15,097 fail2ban.server         [13636]: INFO    Shutdown in progress...
2026-02-04 00:46:15,097 fail2ban.observer       [13636]: INFO    Observer stop ... try to end queue 5 seconds
2026-02-04 00:46:15,118 fail2ban.observer       [13636]: INFO    Observer stopped, 0 events remaining.
2026-02-04 00:46:15,159 fail2ban.server         [13636]: INFO    Stopping all jails
2026-02-04 00:46:15,704 fail2ban.actions        [13636]: NOTICE  [sshd] Flush ticket(s) with iptables
2026-02-04 00:46:15,704 fail2ban.jail           [13636]: INFO    Jail 'sshd' stopped
2026-02-04 00:46:15,704 fail2ban.actions        [13636]: NOTICE  [ssh] Flush ticket(s) with iptablesd
2026-02-04 00:46:15,705 fail2ban.jail           [13636]: INFO    Jail 'ssh' stopped
2026-02-04 00:46:15,705 fail2ban.database       [13636]: INFO    Connection to database closed.
2026-02-04 00:46:15,705 fail2ban.server         [13636]: INFO    Exiting Fail2ban
2026-02-04 00:46:15,937 fail2ban.server         [14536]: INFO    --------------------------------------------------
2026-02-04 00:46:15,937 fail2ban.server         [14536]: INFO    Starting Fail2ban v1.0.2
2026-02-04 00:46:15,938 fail2ban.observer       [14536]: INFO    Observer start...
2026-02-04 00:46:15,944 fail2ban.database       [14536]: INFO    Connected to fail2ban persistent database '/var/lib/fail2ban/fail2ban.sqlite3'
2026-02-04 00:46:15,945 fail2ban.jail           [14536]: INFO    Creating new jail 'sshd'
2026-02-04 00:46:16,488 fail2ban.jail           [14536]: INFO    Jail 'sshd' uses systemd {}
2026-02-04 00:46:16,489 fail2ban.jail           [14536]: INFO    Initiated 'systemd' backend
2026-02-04 00:46:16,490 fail2ban.filter         [14536]: INFO      maxLines: 1
2026-02-04 00:46:16,545 fail2ban.filtersystemd  [14536]: INFO    [sshd] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 00:46:16,546 fail2ban.filter         [14536]: INFO      maxRetry: 4
2026-02-04 00:46:16,546 fail2ban.filter         [14536]: INFO      findtime: 30
2026-02-04 00:46:16,546 fail2ban.actions        [14536]: INFO      banTime: 60
2026-02-04 00:46:16,546 fail2ban.filter         [14536]: INFO      encoding: UTF-8
2026-02-04 00:46:16,547 fail2ban.jail           [14536]: INFO    Creating new jail 'ssh'
2026-02-04 00:46:16,547 fail2ban.jail           [14536]: INFO    Jail 'ssh' uses systemd {}
2026-02-04 00:46:16,551 fail2ban.jail           [14536]: INFO    Initiated 'systemd' backend
2026-02-04 00:46:16,551 fail2ban.filter         [14536]: INFO      maxLines: 1
2026-02-04 00:46:16,552 fail2ban.filtersystemd  [14536]: INFO    [ssh] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 00:46:16,552 fail2ban.filter         [14536]: INFO      maxRetry: 4
2026-02-04 00:46:16,553 fail2ban.filter         [14536]: INFO      findtime: 30
2026-02-04 00:46:16,553 fail2ban.actions        [14536]: INFO      banTime: 60
2026-02-04 00:46:16,553 fail2ban.filter         [14536]: INFO      encoding: UTF-8
2026-02-04 00:46:16,560 fail2ban.filtersystemd  [14536]: INFO    [sshd] Jail is in operation now (process new journal entries)
2026-02-04 00:46:16,561 fail2ban.jail           [14536]: INFO    Jail 'sshd' started
2026-02-04 00:46:16,562 fail2ban.filtersystemd  [14536]: INFO    [ssh] Jail is in operation now (process new journal entries)
2026-02-04 00:46:16,564 fail2ban.jail           [14536]: INFO    Jail 'ssh' started
2026-02-04 00:48:00,870 fail2ban.server         [14536]: INFO    Shutdown in progress...
2026-02-04 00:48:00,870 fail2ban.observer       [14536]: INFO    Observer stop ... try to end queue 5 seconds
2026-02-04 00:48:00,891 fail2ban.observer       [14536]: INFO    Observer stopped, 0 events remaining.
2026-02-04 00:48:00,932 fail2ban.server         [14536]: INFO    Stopping all jails
2026-02-04 00:48:01,222 fail2ban.actions        [14536]: NOTICE  [ssh] Flush ticket(s) with iptablesd
2026-02-04 00:48:01,222 fail2ban.actions        [14536]: NOTICE  [sshd] Flush ticket(s) with iptables
2026-02-04 00:48:01,223 fail2ban.jail           [14536]: INFO    Jail 'sshd' stopped
2026-02-04 00:48:01,223 fail2ban.jail           [14536]: INFO    Jail 'ssh' stopped
2026-02-04 00:48:01,223 fail2ban.database       [14536]: INFO    Connection to database closed.
2026-02-04 00:48:01,224 fail2ban.server         [14536]: INFO    Exiting Fail2ban
2026-02-04 00:48:01,450 fail2ban.server         [15255]: INFO    --------------------------------------------------
2026-02-04 00:48:01,450 fail2ban.server         [15255]: INFO    Starting Fail2ban v1.0.2
2026-02-04 00:48:01,451 fail2ban.observer       [15255]: INFO    Observer start...
2026-02-04 00:48:01,457 fail2ban.database       [15255]: INFO    Connected to fail2ban persistent database '/var/lib/fail2ban/fail2ban.sqlite3'
2026-02-04 00:48:01,458 fail2ban.jail           [15255]: INFO    Creating new jail 'sshd'
2026-02-04 00:48:01,757 fail2ban.jail           [15255]: INFO    Jail 'sshd' uses systemd {}
2026-02-04 00:48:01,758 fail2ban.jail           [15255]: INFO    Initiated 'systemd' backend
2026-02-04 00:48:01,759 fail2ban.filter         [15255]: INFO      maxLines: 1
2026-02-04 00:48:01,777 fail2ban.filtersystemd  [15255]: INFO    [sshd] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 00:48:01,778 fail2ban.filter         [15255]: INFO      maxRetry: 4
2026-02-04 00:48:01,778 fail2ban.filter         [15255]: INFO      findtime: 30
2026-02-04 00:48:01,778 fail2ban.actions        [15255]: INFO      banTime: 60
2026-02-04 00:48:01,778 fail2ban.filter         [15255]: INFO      encoding: UTF-8
2026-02-04 00:48:01,778 fail2ban.jail           [15255]: INFO    Creating new jail 'ssh'
2026-02-04 00:48:01,779 fail2ban.jail           [15255]: INFO    Jail 'ssh' uses systemd {}
2026-02-04 00:48:01,779 fail2ban.jail           [15255]: INFO    Initiated 'systemd' backend
2026-02-04 00:48:01,780 fail2ban.filter         [15255]: INFO      maxLines: 1
2026-02-04 00:48:01,781 fail2ban.filtersystemd  [15255]: INFO    [ssh] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 00:48:01,781 fail2ban.filter         [15255]: INFO      maxRetry: 4
2026-02-04 00:48:01,781 fail2ban.filter         [15255]: INFO      findtime: 30
2026-02-04 00:48:01,781 fail2ban.actions        [15255]: INFO      banTime: 60
2026-02-04 00:48:01,781 fail2ban.filter         [15255]: INFO      encoding: UTF-8
2026-02-04 00:48:01,784 fail2ban.filtersystemd  [15255]: INFO    [sshd] Jail is in operation now (process new journal entries)
2026-02-04 00:48:01,785 fail2ban.jail           [15255]: INFO    Jail 'sshd' started
2026-02-04 00:48:01,786 fail2ban.filtersystemd  [15255]: INFO    [ssh] Jail is in operation now (process new journal entries)
2026-02-04 00:48:01,787 fail2ban.jail           [15255]: INFO    Jail 'ssh' started
2026-02-04 00:49:15,282 fail2ban.server         [15255]: INFO    Shutdown in progress...
2026-02-04 00:49:15,282 fail2ban.observer       [15255]: INFO    Observer stop ... try to end queue 5 seconds
2026-02-04 00:49:15,303 fail2ban.observer       [15255]: INFO    Observer stopped, 0 events remaining.
2026-02-04 00:49:15,344 fail2ban.server         [15255]: INFO    Stopping all jails
2026-02-04 00:49:15,828 fail2ban.actions        [15255]: NOTICE  [ssh] Flush ticket(s) with iptablesd
2026-02-04 00:49:15,828 fail2ban.actions        [15255]: NOTICE  [sshd] Flush ticket(s) with iptables
2026-02-04 00:49:15,829 fail2ban.jail           [15255]: INFO    Jail 'sshd' stopped
2026-02-04 00:49:15,829 fail2ban.jail           [15255]: INFO    Jail 'ssh' stopped
2026-02-04 00:49:15,829 fail2ban.database       [15255]: INFO    Connection to database closed.
2026-02-04 00:49:15,829 fail2ban.server         [15255]: INFO    Exiting Fail2ban
2026-02-04 00:49:53,571 fail2ban.server         [16027]: INFO    --------------------------------------------------
2026-02-04 00:49:53,571 fail2ban.server         [16027]: INFO    Starting Fail2ban v1.0.2
2026-02-04 00:49:53,572 fail2ban.observer       [16027]: INFO    Observer start...
2026-02-04 00:49:53,579 fail2ban.database       [16027]: INFO    Connected to fail2ban persistent database '/var/lib/fail2ban/fail2ban.sqlite3'
2026-02-04 00:49:53,580 fail2ban.jail           [16027]: INFO    Creating new jail 'sshd'
2026-02-04 00:49:53,847 fail2ban.jail           [16027]: INFO    Jail 'sshd' uses systemd {}
2026-02-04 00:49:53,848 fail2ban.jail           [16027]: INFO    Initiated 'systemd' backend
2026-02-04 00:49:53,850 fail2ban.filter         [16027]: INFO      maxLines: 1
2026-02-04 00:49:53,870 fail2ban.filtersystemd  [16027]: INFO    [sshd] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 00:49:53,871 fail2ban.filter         [16027]: INFO      maxRetry: 4
2026-02-04 00:49:53,871 fail2ban.filter         [16027]: INFO      findtime: 30
2026-02-04 00:49:53,871 fail2ban.actions        [16027]: INFO      banTime: 60
2026-02-04 00:49:53,871 fail2ban.filter         [16027]: INFO      encoding: UTF-8
2026-02-04 00:49:53,872 fail2ban.jail           [16027]: INFO    Creating new jail 'ssh'
2026-02-04 00:49:53,872 fail2ban.jail           [16027]: INFO    Jail 'ssh' uses systemd {}
2026-02-04 00:49:53,872 fail2ban.jail           [16027]: INFO    Initiated 'systemd' backend
2026-02-04 00:49:53,873 fail2ban.filter         [16027]: INFO      maxLines: 1
2026-02-04 00:49:53,874 fail2ban.filtersystemd  [16027]: INFO    [ssh] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 00:49:53,874 fail2ban.filter         [16027]: INFO      maxRetry: 4
2026-02-04 00:49:53,874 fail2ban.filter         [16027]: INFO      findtime: 30
2026-02-04 00:49:53,874 fail2ban.actions        [16027]: INFO      banTime: 60
2026-02-04 00:49:53,874 fail2ban.filter         [16027]: INFO      encoding: UTF-8
2026-02-04 00:49:53,877 fail2ban.filtersystemd  [16027]: INFO    [sshd] Jail is in operation now (process new journal entries)
2026-02-04 00:49:53,878 fail2ban.jail           [16027]: INFO    Jail 'sshd' started
2026-02-04 00:49:53,879 fail2ban.filtersystemd  [16027]: INFO    [ssh] Jail is in operation now (process new journal entries)
2026-02-04 00:49:53,880 fail2ban.jail           [16027]: INFO    Jail 'ssh' started
2026-02-04 00:55:06,962 fail2ban.server         [16027]: INFO    Shutdown in progress...
2026-02-04 00:55:06,963 fail2ban.observer       [16027]: INFO    Observer stop ... try to end queue 5 seconds
2026-02-04 00:55:06,983 fail2ban.observer       [16027]: INFO    Observer stopped, 0 events remaining.
2026-02-04 00:55:07,024 fail2ban.server         [16027]: INFO    Stopping all jails
2026-02-04 00:55:07,266 fail2ban.actions        [16027]: NOTICE  [ssh] Flush ticket(s) with iptablesd
2026-02-04 00:55:07,267 fail2ban.actions        [16027]: NOTICE  [sshd] Flush ticket(s) with iptables
2026-02-04 00:55:07,267 fail2ban.jail           [16027]: INFO    Jail 'sshd' stopped
2026-02-04 00:55:07,267 fail2ban.jail           [16027]: INFO    Jail 'ssh' stopped
2026-02-04 00:55:07,268 fail2ban.database       [16027]: INFO    Connection to database closed.
2026-02-04 00:55:07,268 fail2ban.server         [16027]: INFO    Exiting Fail2ban
2026-02-04 00:55:07,516 fail2ban.server         [18142]: INFO    --------------------------------------------------
2026-02-04 00:55:07,516 fail2ban.server         [18142]: INFO    Starting Fail2ban v1.0.2
2026-02-04 00:55:07,517 fail2ban.observer       [18142]: INFO    Observer start...
2026-02-04 00:55:07,523 fail2ban.database       [18142]: INFO    Connected to fail2ban persistent database '/var/lib/fail2ban/fail2ban.sqlite3'
2026-02-04 00:55:07,524 fail2ban.jail           [18142]: INFO    Creating new jail 'sshd'
2026-02-04 00:55:07,809 fail2ban.jail           [18142]: INFO    Jail 'sshd' uses systemd {}
2026-02-04 00:55:07,810 fail2ban.jail           [18142]: INFO    Initiated 'systemd' backend
2026-02-04 00:55:07,811 fail2ban.filter         [18142]: INFO      maxLines: 1
2026-02-04 00:55:07,832 fail2ban.filtersystemd  [18142]: INFO    [sshd] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 00:55:07,832 fail2ban.filter         [18142]: INFO      maxRetry: 4
2026-02-04 00:55:07,833 fail2ban.filter         [18142]: INFO      findtime: 30
2026-02-04 00:55:07,833 fail2ban.actions        [18142]: INFO      banTime: 60
2026-02-04 00:55:07,833 fail2ban.filter         [18142]: INFO      encoding: UTF-8
2026-02-04 00:55:07,833 fail2ban.jail           [18142]: INFO    Creating new jail 'ssh'
2026-02-04 00:55:07,833 fail2ban.jail           [18142]: INFO    Jail 'ssh' uses systemd {}
2026-02-04 00:55:07,834 fail2ban.jail           [18142]: INFO    Initiated 'systemd' backend
2026-02-04 00:55:07,834 fail2ban.filter         [18142]: INFO      maxLines: 1
2026-02-04 00:55:07,835 fail2ban.filtersystemd  [18142]: INFO    [ssh] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 00:55:07,836 fail2ban.filter         [18142]: INFO      maxRetry: 4
2026-02-04 00:55:07,836 fail2ban.filter         [18142]: INFO      findtime: 60
2026-02-04 00:55:07,836 fail2ban.actions        [18142]: INFO      banTime: 60
2026-02-04 00:55:07,836 fail2ban.filter         [18142]: INFO      encoding: UTF-8
2026-02-04 00:55:07,838 fail2ban.filtersystemd  [18142]: INFO    [sshd] Jail is in operation now (process new journal entries)
2026-02-04 00:55:07,840 fail2ban.jail           [18142]: INFO    Jail 'sshd' started
2026-02-04 00:55:07,841 fail2ban.filtersystemd  [18142]: INFO    [ssh] Jail is in operation now (process new journal entries)
2026-02-04 00:55:07,842 fail2ban.jail           [18142]: INFO    Jail 'ssh' started
2026-02-04 01:08:00,504 fail2ban.server         [18142]: INFO    Shutdown in progress...
2026-02-04 01:08:00,504 fail2ban.observer       [18142]: INFO    Observer stop ... try to end queue 5 seconds
2026-02-04 01:08:00,524 fail2ban.observer       [18142]: INFO    Observer stopped, 0 events remaining.
2026-02-04 01:08:00,565 fail2ban.server         [18142]: INFO    Stopping all jails
2026-02-04 01:08:00,649 fail2ban.actions        [18142]: NOTICE  [sshd] Flush ticket(s) with iptables
2026-02-04 01:08:00,649 fail2ban.actions        [18142]: NOTICE  [ssh] Flush ticket(s) with iptablesd
2026-02-04 01:08:00,724 fail2ban.jail           [18142]: INFO    Jail 'sshd' stopped
2026-02-04 01:08:00,724 fail2ban.jail           [18142]: INFO    Jail 'ssh' stopped
2026-02-04 01:08:00,724 fail2ban.database       [18142]: INFO    Connection to database closed.
2026-02-04 01:08:00,724 fail2ban.server         [18142]: INFO    Exiting Fail2ban
2026-02-04 01:09:20,875 fail2ban.server         [21002]: INFO    --------------------------------------------------
2026-02-04 01:09:20,876 fail2ban.server         [21002]: INFO    Starting Fail2ban v1.0.2
2026-02-04 01:09:20,877 fail2ban.observer       [21002]: INFO    Observer start...
2026-02-04 01:09:20,882 fail2ban.database       [21002]: INFO    Connected to fail2ban persistent database '/var/lib/fail2ban/fail2ban.sqlite3'
2026-02-04 01:09:20,882 fail2ban.jail           [21002]: INFO    Creating new jail 'sshd'
2026-02-04 01:09:21,156 fail2ban.jail           [21002]: INFO    Jail 'sshd' uses systemd {}
2026-02-04 01:09:21,157 fail2ban.jail           [21002]: INFO    Initiated 'systemd' backend
2026-02-04 01:09:21,158 fail2ban.filter         [21002]: INFO      maxLines: 1
2026-02-04 01:09:21,179 fail2ban.filtersystemd  [21002]: INFO    [sshd] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 01:09:21,179 fail2ban.filter         [21002]: INFO      maxRetry: 4
2026-02-04 01:09:21,179 fail2ban.filter         [21002]: INFO      findtime: 30
2026-02-04 01:09:21,179 fail2ban.actions        [21002]: INFO      banTime: 60
2026-02-04 01:09:21,180 fail2ban.filter         [21002]: INFO      encoding: UTF-8
2026-02-04 01:09:21,180 fail2ban.jail           [21002]: INFO    Creating new jail 'ssh'
2026-02-04 01:09:21,180 fail2ban.jail           [21002]: INFO    Jail 'ssh' uses systemd {}
2026-02-04 01:09:21,181 fail2ban.jail           [21002]: INFO    Initiated 'systemd' backend
2026-02-04 01:09:21,182 fail2ban.filter         [21002]: INFO      maxLines: 1
2026-02-04 01:09:21,183 fail2ban.filtersystemd  [21002]: INFO    [ssh] Added journal match for: '_SYSTEMD_UNIT=sshd.service + _COMM=sshd'
2026-02-04 01:09:21,183 fail2ban.filter         [21002]: INFO      maxRetry: 4
2026-02-04 01:09:21,183 fail2ban.filter         [21002]: INFO      findtime: 60
2026-02-04 01:09:21,183 fail2ban.actions        [21002]: INFO      banTime: 60
2026-02-04 01:09:21,183 fail2ban.filter         [21002]: INFO      encoding: UTF-8
2026-02-04 01:09:21,185 fail2ban.filtersystemd  [21002]: INFO    [sshd] Jail is in operation now (process new journal entries)
2026-02-04 01:09:21,186 fail2ban.jail           [21002]: INFO    Jail 'sshd' started
2026-02-04 01:09:21,188 fail2ban.filtersystemd  [21002]: INFO    [ssh] Jail is in operation now (process new journal entries)
2026-02-04 01:09:21,189 fail2ban.jail           [21002]: INFO    Jail 'ssh' started
2026-02-04 01:51:31,713 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:31
2026-02-04 01:51:31,716 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:31
2026-02-04 01:51:32,458 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,458 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,459 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,460 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,460 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,461 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,461 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,462 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,463 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,464 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,464 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,465 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,465 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,466 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,466 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,466 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,467 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,467 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,467 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,469 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,470 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,470 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,472 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,469 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,473 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,474 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,474 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,475 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,475 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,476 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,478 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,478 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:32
2026-02-04 01:51:32,538 fail2ban.actions        [21002]: NOTICE  [sshd] Ban 192.168.0.114
2026-02-04 01:51:32,541 fail2ban.actions        [21002]: NOTICE  [ssh] Ban 192.168.0.114
2026-02-04 01:51:33,958 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,958 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,959 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,959 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,960 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,960 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,961 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,984 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,985 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,985 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,985 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,986 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,986 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,986 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,987 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,987 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,987 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,988 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,989 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,989 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,989 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,990 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,990 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,991 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,991 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,992 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,992 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,992 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,993 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,993 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,993 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:51:33,994 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:51:33
2026-02-04 01:52:33,853 fail2ban.actions        [21002]: NOTICE  [sshd] Unban 192.168.0.114
2026-02-04 01:52:33,868 fail2ban.actions        [21002]: NOTICE  [ssh] Unban 192.168.0.114
2026-02-04 01:52:34,708 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:52:34
2026-02-04 01:52:34,709 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:52:34
2026-02-04 01:52:34,709 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:52:34
2026-02-04 01:52:34,711 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:52:34
2026-02-04 01:52:35,822 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:52:35
2026-02-04 01:52:35,823 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:52:35
2026-02-04 01:52:35,824 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:52:35
2026-02-04 01:52:35,824 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:52:35
2026-02-04 01:52:35,870 fail2ban.actions        [21002]: NOTICE  [sshd] Ban 192.168.0.114
2026-02-04 01:52:35,887 fail2ban.actions        [21002]: NOTICE  [ssh] Ban 192.168.0.114
2026-02-04 01:52:36,165 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:52:35
2026-02-04 01:52:36,166 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:52:35
2026-02-04 01:52:36,166 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:52:36
2026-02-04 01:52:36,166 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:52:36
2026-02-04 01:52:38,316 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:52:38
2026-02-04 01:52:38,316 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:52:38
2026-02-04 01:52:38,317 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:52:38
2026-02-04 01:52:38,317 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:52:38
2026-02-04 01:53:38,357 fail2ban.actions        [21002]: NOTICE  [ssh] Unban 192.168.0.114
2026-02-04 01:53:38,545 fail2ban.actions        [21002]: NOTICE  [sshd] Unban 192.168.0.114
2026-02-04 01:53:43,207 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:53:42
2026-02-04 01:53:43,208 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:53:42
2026-02-04 01:53:43,209 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:53:42
2026-02-04 01:53:43,209 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:53:42
2026-02-04 01:53:43,210 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:53:42
2026-02-04 01:53:43,211 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:53:42
2026-02-04 01:53:43,212 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:53:42
2026-02-04 01:53:43,213 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:53:42
2026-02-04 01:53:43,577 fail2ban.actions        [21002]: NOTICE  [ssh] Ban 192.168.0.114
2026-02-04 01:53:43,765 fail2ban.actions        [21002]: NOTICE  [sshd] Ban 192.168.0.114
2026-02-04 01:53:44,958 fail2ban.filter         [21002]: INFO    [sshd] Found 192.168.0.114 - 2026-02-04 01:53:44
2026-02-04 01:53:44,959 fail2ban.filter         [21002]: INFO    [ssh] Found 192.168.0.114 - 2026-02-04 01:53:44
2026-02-04 15:00:42,558 fail2ban.actions        [21002]: NOTICE  [ssh] Unban 192.168.0.114
2026-02-04 15:00:42,747 fail2ban.actions        [21002]: NOTICE  [sshd] Unban 192.168.0.114
```
Лог fast.log suricata:
```
02/03/2026-21:10:57.050554  [**] [1:2013504:6] ET POLICY GNU/Linux APT User-Agent Outbound likely related to package management [**] [Classification: Not Suspicious Traffic] [Priority: 3] {TCP} 192.168.0.109:48160 -> 146.75.122.132:80
02/03/2026-21:10:57.184538  [**] [1:2013504:6] ET POLICY GNU/Linux APT User-Agent Outbound likely related to package management [**] [Classification: Not Suspicious Traffic] [Priority: 3] {TCP} 192.168.0.109:48168 -> 146.75.122.132:80
02/03/2026-21:10:57.248187  [**] [1:2013504:6] ET POLICY GNU/Linux APT User-Agent Outbound likely related to package management [**] [Classification: Not Suspicious Traffic] [Priority: 3] {TCP} 192.168.0.109:48168 -> 146.75.122.132:80
02/03/2026-21:10:57.451345  [**] [1:2013504:6] ET POLICY GNU/Linux APT User-Agent Outbound likely related to package management [**] [Classification: Not Suspicious Traffic] [Priority: 3] {TCP} 192.168.0.109:48160 -> 146.75.122.132:80
02/03/2026-21:10:57.682605  [**] [1:2013504:6] ET POLICY GNU/Linux APT User-Agent Outbound likely related to package management [**] [Classification: Not Suspicious Traffic] [Priority: 3] {TCP} 192.168.0.109:48160 -> 146.75.122.132:80
02/04/2026-01:15:37.630739  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:33142 -> 192.168.0.109:3306
02/04/2026-01:15:37.685438  [**] [1:2002910:6] ET SCAN Potential VNC Scan 5800-5820 [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:40510 -> 192.168.0.109:5811
02/04/2026-01:15:37.700584  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:49198 -> 192.168.0.109:1433
02/04/2026-01:15:37.703880  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:35986 -> 192.168.0.109:1521
02/04/2026-01:15:37.722123  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:51926 -> 192.168.0.109:5432
02/04/2026-01:16:13.163575  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:61998 -> 192.168.0.109:3306
02/04/2026-01:16:13.166181  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:61998 -> 192.168.0.109:1433
02/04/2026-01:16:13.180605  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:61998 -> 192.168.0.109:5432
02/04/2026-01:16:13.184326  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:61998 -> 192.168.0.109:1521
02/04/2026-01:16:34.763836  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:41230 -> 192.168.0.109:3306
02/04/2026-01:16:34.795209  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:41230 -> 192.168.0.109:1521
02/04/2026-01:16:34.807283  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:41230 -> 192.168.0.109:1433
02/04/2026-01:16:34.823545  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.0.114:41230 -> 192.168.0.109:5432
02/04/2026-01:16:41.009809  [**] [1:2009358:6] ET SCAN Nmap Scripting Engine User-Agent Detected (Nmap Scripting Engine) [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40476 -> 192.168.0.109:80
02/04/2026-01:16:41.009809  [**] [1:2024364:4] ET SCAN Possible Nmap User-Agent Observed [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40476 -> 192.168.0.109:80
02/04/2026-01:16:41.010459  [**] [1:2009358:6] ET SCAN Nmap Scripting Engine User-Agent Detected (Nmap Scripting Engine) [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40480 -> 192.168.0.109:80
02/04/2026-01:16:41.010459  [**] [1:2024364:4] ET SCAN Possible Nmap User-Agent Observed [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40480 -> 192.168.0.109:80
02/04/2026-01:16:41.019183  [**] [1:2009358:6] ET SCAN Nmap Scripting Engine User-Agent Detected (Nmap Scripting Engine) [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40506 -> 192.168.0.109:80
02/04/2026-01:16:41.019183  [**] [1:2024364:4] ET SCAN Possible Nmap User-Agent Observed [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40506 -> 192.168.0.109:80
02/04/2026-01:16:41.019779  [**] [1:2009358:6] ET SCAN Nmap Scripting Engine User-Agent Detected (Nmap Scripting Engine) [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40508 -> 192.168.0.109:80
02/04/2026-01:16:41.019779  [**] [1:2024364:4] ET SCAN Possible Nmap User-Agent Observed [**] [Classification: Web Application Attack] [Priority: 1] {TCP} 192.168.0.114:40508 -> 192.168.0.109:80
02/04/2026-01:51:31.617438  [**] [1:2001219:20] ET SCAN Potential SSH Scan [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41092 -> 192.168.0.109:22
02/04/2026-01:51:31.617438  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41092 -> 192.168.0.109:22
02/04/2026-01:51:31.622734  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41118 -> 192.168.0.109:22
02/04/2026-01:51:31.627398  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41160 -> 192.168.0.109:22
02/04/2026-01:51:31.704688  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41150 -> 192.168.0.109:22
02/04/2026-01:51:31.709336  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41176 -> 192.168.0.109:22
02/04/2026-01:51:33.814359  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41210 -> 192.168.0.109:22
02/04/2026-01:51:34.421496  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41266 -> 192.168.0.109:22
02/04/2026-01:51:34.502932  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41302 -> 192.168.0.109:22
02/04/2026-01:51:35.399873  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41240 -> 192.168.0.109:22
02/04/2026-01:51:35.495567  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41194 -> 192.168.0.109:22
02/04/2026-01:51:35.495880  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41274 -> 192.168.0.109:22
02/04/2026-01:51:36.040293  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41078 -> 192.168.0.109:22
02/04/2026-01:51:36.040294  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41086 -> 192.168.0.109:22
02/04/2026-01:51:36.071447  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41092 -> 192.168.0.109:22
02/04/2026-01:51:36.103792  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41102 -> 192.168.0.109:22
02/04/2026-01:51:36.135999  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41118 -> 192.168.0.109:22
02/04/2026-01:51:36.136000  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41094 -> 192.168.0.109:22
02/04/2026-01:51:36.136001  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41096 -> 192.168.0.109:22
02/04/2026-01:51:36.167384  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41122 -> 192.168.0.109:22
02/04/2026-01:51:36.167385  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41064 -> 192.168.0.109:22
02/04/2026-01:51:36.167385  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41120 -> 192.168.0.109:22
02/04/2026-01:51:36.199523  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:41098 -> 192.168.0.109:22
02/04/2026-01:51:37.063832  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41220 -> 192.168.0.109:22
02/04/2026-01:51:37.512347  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41268 -> 192.168.0.109:22
02/04/2026-01:51:37.544536  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41312 -> 192.168.0.109:22
02/04/2026-01:51:41.480600  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41240 -> 192.168.0.109:22
02/04/2026-01:51:41.736677  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41292 -> 192.168.0.109:22
02/04/2026-01:51:42.951806  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39496 -> 192.168.0.109:22
02/04/2026-01:51:45.596715  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39526 -> 192.168.0.109:22
02/04/2026-01:51:49.415875  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41220 -> 192.168.0.109:22
02/04/2026-01:51:49.671981  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41266 -> 192.168.0.109:22
02/04/2026-01:51:49.928101  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41302 -> 192.168.0.109:22
02/04/2026-01:51:51.144262  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39556 -> 192.168.0.109:22
02/04/2026-01:51:53.576654  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:37556 -> 192.168.0.109:22
02/04/2026-01:51:55.230159  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:37584 -> 192.168.0.109:22
02/04/2026-01:51:57.448005  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:37600 -> 192.168.0.109:22
02/04/2026-01:51:59.486590  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:37638 -> 192.168.0.109:22
02/04/2026-01:52:03.709285  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56248 -> 192.168.0.109:22
02/04/2026-01:52:05.799919  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41266 -> 192.168.0.109:22
02/04/2026-01:52:05.832472  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56306 -> 192.168.0.109:22
02/04/2026-01:52:06.055931  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:41276 -> 192.168.0.109:22
02/04/2026-01:52:06.458431  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56354 -> 192.168.0.109:22
02/04/2026-01:52:06.544056  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56400 -> 192.168.0.109:22
02/04/2026-01:52:06.856636  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56320 -> 192.168.0.109:22
02/04/2026-01:52:07.464628  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56354 -> 192.168.0.109:22
02/04/2026-01:52:07.560495  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56400 -> 192.168.0.109:22
02/04/2026-01:52:08.840129  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56290 -> 192.168.0.109:22
02/04/2026-01:52:09.448312  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56328 -> 192.168.0.109:22
02/04/2026-01:52:09.544223  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56392 -> 192.168.0.109:22
02/04/2026-01:52:10.270932  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56442 -> 192.168.0.109:22
02/04/2026-01:52:12.415629  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:35558 -> 192.168.0.109:22
02/04/2026-01:52:13.288404  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56442 -> 192.168.0.109:22
02/04/2026-01:52:13.736208  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56400 -> 192.168.0.109:22
02/04/2026-01:52:13.736211  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56354 -> 192.168.0.109:22
02/04/2026-01:52:14.952322  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:35580 -> 192.168.0.109:22
02/04/2026-01:52:16.200728  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:35570 -> 192.168.0.109:22
02/04/2026-01:52:18.184294  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:35594 -> 192.168.0.109:22
02/04/2026-01:52:19.215105  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:35608 -> 192.168.0.109:22
02/04/2026-01:52:20.232426  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:35608 -> 192.168.0.109:22
02/04/2026-01:52:21.416228  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:35602 -> 192.168.0.109:22
02/04/2026-01:52:21.928611  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56370 -> 192.168.0.109:22
02/04/2026-01:52:22.142125  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:43464 -> 192.168.0.109:22
02/04/2026-01:52:23.464350  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:35626 -> 192.168.0.109:22
02/04/2026-01:52:25.512645  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56442 -> 192.168.0.109:22
02/04/2026-01:52:26.728712  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:43496 -> 192.168.0.109:22
02/04/2026-01:52:27.591995  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:43494 -> 192.168.0.109:22
02/04/2026-01:52:28.584241  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:35570 -> 192.168.0.109:22
02/04/2026-01:52:29.960725  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:43530 -> 192.168.0.109:22
02/04/2026-01:52:31.263967  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:43546 -> 192.168.0.109:22
02/04/2026-01:52:33.405473  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36888 -> 192.168.0.109:22
02/04/2026-01:52:35.495998  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36878 -> 192.168.0.109:22
02/04/2026-01:52:37.800268  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56340 -> 192.168.0.109:22
02/04/2026-01:52:38.056403  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56392 -> 192.168.0.109:22
02/04/2026-01:52:38.508785  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36940 -> 192.168.0.109:22
02/04/2026-01:52:38.795387  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36988 -> 192.168.0.109:22
02/04/2026-01:52:39.528746  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36940 -> 192.168.0.109:22
02/04/2026-01:52:39.943391  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:36878 -> 192.168.0.109:22
02/04/2026-01:52:40.040027  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:37000 -> 192.168.0.109:22
02/04/2026-01:52:41.320640  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36938 -> 192.168.0.109:22
02/04/2026-01:52:41.640328  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:56442 -> 192.168.0.109:22
02/04/2026-01:52:41.799727  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:35626 -> 192.168.0.109:22
02/04/2026-01:52:43.176128  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:37010 -> 192.168.0.109:22
02/04/2026-01:52:44.712140  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:35570 -> 192.168.0.109:22
02/04/2026-01:52:45.736563  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36964 -> 192.168.0.109:22
02/04/2026-01:52:45.992741  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36988 -> 192.168.0.109:22
02/04/2026-01:52:48.456303  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:57856 -> 192.168.0.109:22
02/04/2026-01:52:49.672519  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:57868 -> 192.168.0.109:22
02/04/2026-01:52:51.688321  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:57868 -> 192.168.0.109:22
02/04/2026-01:52:53.672896  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36938 -> 192.168.0.109:22
02/04/2026-01:52:54.440319  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:37000 -> 192.168.0.109:22
02/04/2026-01:52:56.156520  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:34540 -> 192.168.0.109:22
02/04/2026-01:52:57.512077  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:57882 -> 192.168.0.109:22
02/04/2026-01:52:58.738345  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:34562 -> 192.168.0.109:22
02/04/2026-01:52:59.976630  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:34566 -> 192.168.0.109:22
02/04/2026-01:53:01.054364  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:34598 -> 192.168.0.109:22
02/04/2026-01:53:03.272328  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39572 -> 192.168.0.109:22
02/04/2026-01:53:05.192348  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:34556 -> 192.168.0.109:22
02/04/2026-01:53:07.656850  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39582 -> 192.168.0.109:22
02/04/2026-01:53:09.544695  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39572 -> 192.168.0.109:22
02/04/2026-01:53:10.056180  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36948 -> 192.168.0.109:22
02/04/2026-01:53:10.312157  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36988 -> 192.168.0.109:22
02/04/2026-01:53:10.827164  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39642 -> 192.168.0.109:22
02/04/2026-01:53:11.592829  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:34540 -> 192.168.0.109:22
02/04/2026-01:53:12.062476  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36738 -> 192.168.0.109:22
02/04/2026-01:53:13.032768  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39598 -> 192.168.0.109:22
02/04/2026-01:53:13.608586  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39630 -> 192.168.0.109:22
02/04/2026-01:53:14.312521  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39668 -> 192.168.0.109:22
02/04/2026-01:53:16.136802  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36780 -> 192.168.0.109:22
02/04/2026-01:53:16.456626  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39594 -> 192.168.0.109:22
02/04/2026-01:53:17.736144  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39614 -> 192.168.0.109:22
02/04/2026-01:53:18.984599  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36804 -> 192.168.0.109:22
02/04/2026-01:53:20.296577  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36748 -> 192.168.0.109:22
02/04/2026-01:53:22.045988  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:46360 -> 192.168.0.109:22
02/04/2026-01:53:23.624428  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36790 -> 192.168.0.109:22
02/04/2026-01:53:24.478335  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:46366 -> 192.168.0.109:22
02/04/2026-01:53:26.142282  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:46382 -> 192.168.0.109:22
02/04/2026-01:53:27.464610  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36828 -> 192.168.0.109:22
02/04/2026-01:53:28.373381  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:46394 -> 192.168.0.109:22
02/04/2026-01:53:29.384536  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:46394 -> 192.168.0.109:22
02/04/2026-01:53:32.840559  [**] [1:2001219:20] ET SCAN Potential SSH Scan [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:46372 -> 192.168.0.109:22
02/04/2026-01:53:32.840559  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:46372 -> 192.168.0.109:22
02/04/2026-01:53:38.216402  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:39582 -> 192.168.0.109:22
02/04/2026-01:53:43.592376  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.0.114:36738 -> 192.168.0.109:22
02/04/2026-01:53:47.016140  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:39590 -> 192.168.0.109:22
02/04/2026-01:53:47.047358  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:39592 -> 192.168.0.109:22
02/04/2026-01:53:47.272148  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:39594 -> 192.168.0.109:22
02/04/2026-01:53:48.071893  [**] [1:2210054:1] SURICATA STREAM excessive retransmissions [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.0.114:39668 -> 192.168.0.109:22
```
Все логи suricata и fail2ban находятся [здесь](files/z2/logs/).</br>
В логе fail2ban появились записи о попытках проникновения на защищаемый хост, а также сообщения о блокировке и разблокеровке адреса атакующей машине. Последнее сообщение о разблокировке ip адреса "злоумышленника" и отсутствие сообщений о его последжующей блокировки связано с тем, что в ВМ "злоумышленника" был произведён легальный вход по ssh на защищаемую ВМ.</br>
Суриката также отметила попытки проникновения, что было продемонстрированно новыми записями в её логи.</br>
Подробности установки и настройки ПО для атаки и защиты представлены [здесь](files/instructions/z1/).