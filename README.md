# Purple Team Labs

I investigate what defenders can see during authorized security exercises. Each case connects a user action to the telemetry it leaves behind and explains how far that evidence supports a conclusion.

## Web investigations

| Case | Question | Finding |
| --- | --- | --- |
| [1.1 · Directory traversal](01-web-exploitation/1.1-directory-traversal/README.md) | Did the request expose a file? | Wazuh identified the attempt. HTTP 200 alone left the impact open. |
| [1.2 · Encoded traversal](01-web-exploitation/1.2-encoded-directory-traversal/README.md) | What did the application return? | The response confirmed file disclosure. Wazuh alerted on replay. |
| [1.3 · PHP wrappers](01-web-exploitation/1.3-php-wrappers/README.md) | What do two alert hits establish? | Burp decoded HTML from the response. The matching rule still needs verification. |
| [1.4 · Classic SQL injection](01-web-exploitation/1.4-classic-sqli/README.md) | Can a web log prove a login bypass? | The server returned HTTP 200 for an admin page. The authorization decision remains unknown. |
| [1.5 · UNION-based SQL injection](01-web-exploitation/1.5-union-based-sqli/README.md) | Which responses exposed data? | The search page displayed database metadata and lab account records. Elastic returned nine archived events. |
| [1.6 · sqlmap detection](01-web-exploitation/1.6-sqlmap-detection/README.md) | Did the alert timeline match the lab run? | Both Wazuh views peaked around 21:45. Different search windows prevent a coverage estimate. |

## Network investigations

| Case | Question | Finding |
| --- | --- | --- |
| [2.1 · Nmap detection](02-network-exploitation/2.1-nmap-detection/README.md) | What explains the two bursts in Arkime? | The lab client contacted many ports on one host. The IDS policy was enabled, but a matching alert remains unverified. |
| [2.2 · Enum4linux detection](02-network-exploitation/2.2-enum4linux-detection/README.md) | Which of the 59 sessions fit the lab run? | One client started four pairs of TCP sessions on ports 139 and 445. The two visible UDP sessions came from another client. |
| [2.3 · FTP brute force detection](02-network-exploitation/2.3-ftp-brute-forcing/README.md) | Did five FTP sessions mean five failed logins? | The console showed one rejection. Two sessions carried no data, and the IDS threshold counted matching packets. |
| [2.4 · SSH brute force detection](02-network-exploitation/2.4-ssh-brute-forcing/README.md) | Why did two login failures produce three TCP sessions and one Wazuh hit? | The first session carried no data. The final session shared a source port with the archived failure, though the raw and indexed dates differed. |
| [2.5 · Telnet brute force detection](02-network-exploitation/2.5-telnet-brute-forcing/README.md) | Did both hosts reject passwords? | The client could not connect to Host A and reported two incorrect logins on Host B. Wazuh recorded connections only. |
| [2.6 · VNC brute force detection](02-network-exploitation/2.6-vnc-brute-forcing/README.md) | Did the client reach authentication? | Arkime captured two packets with zero data bytes. All four Wazuh hits belonged to other hosts. |
| [2.7 · MySQL exploitation](02-network-exploitation/2.7-mysql-exploitation/README.md) | Did the traffic reach MySQL authentication? | Arkime showed two sessions in one view and three in another. Both recorded zero application bytes. |

## Host investigations

| Case | Question | Finding |
| --- | --- | --- |
| [3.1 · winPEAS detection](03-host-exploitation/3.1-winpeas-detection/README.md) | What tied a registry read to winPEAS? | PowerShell logged the script path. The collected file matched the Windows hash. A live alert remains unverified. |
| [3.2 · Linux SUID detection](03-host-exploitation/3.2-suid-detection/README.md) | Did effective UID 0 prove a compromise? | The password utility behaved as expected. A separate root-owned SUID file was writable by everyone. |
| [3.3 · Writable service executable](03-host-exploitation/3.3-writable-service-executable/README.md) | Did the service change lead to a SYSTEM shell? | Windows accepted the change. Arkime recorded 15 SYNs with no captured reply. A shell remains unconfirmed. |
| [3.4 · Unquoted service path](03-host-exploitation/3.4-unquoted-service-path/README.md) | Which process owned the connection after startup? | Windows started Updatetask. The highlighted TCP 443 connection belonged to Explorer, PID 696. |
| [3.5 · Windows scheduled task](03-host-exploitation/3.5-windows-scheduled-task/README.md) | Did Task Scheduler launch the connected process? | The task pointed to a different directory. The connected Disk.exe ran from Downloads with Explorer as its parent. |
| [3.6 · Linux scheduled task](03-host-exploitation/3.6-linux-scheduled-task/README.md) | Did cron launch the script I observed? | The shell and Bash ran as root with the scheduled path. The live rows left the shell's parent unidentified. |

## Active Directory investigations

| Case | Question | Finding |
| --- | --- | --- |
| [4.1 · WMI-based initial access](04-ad-exploitation/4.1-wmi-initial-access/README.md) | Which Windows logons matched the network traffic? | Four successful NTLM logons matched TCP 135 sessions by host pair, client port and time. The terminal returned the lab account. |
| [4.2 · SMB-based initial access](04-ad-exploitation/4.2-smb-initial-access/README.md) | Which logons belonged to the SMB connections? | Four NTLM logons matched TCP 445 sessions. Client ports distinguished two logons just 45 milliseconds apart. |
| [4.3 · WinRM-based initial access](04-ad-exploitation/4.3-winrm-initial-access/README.md) | Which process hosted PowerShell? | Event 53504 and osquery pointed to `wsmprovhost.exe` at PID 3472. Arkime showed later traffic to `/wsman`. |

## Web lab architecture

The web cases follow access logs into Elastic. Exercises 1.1–1.3 and 1.5 also examine network IDS policies. Exercise 1.4 focuses on the login response and the web access log. Exercise 1.6 compares archived events with alert records.

```mermaid
flowchart TD
    client["Lab client"] -->|HTTP request| web["Web application"]
    web -->|Records request and status| log["Web access log"]
    log -->|Decode and classify| wazuh["Wazuh"]
    wazuh -->|Indexed event| elastic["Elastic Discover"]
    policy["IDSTower · enabled policy"] -.->|Configures HTTP inspection| ids["Network IDS"]
    client -.->|HTTP traffic in scope| ids
```

Solid arrows trace the application logging path. Dotted arrows show the logical scope of the IDS policy. Sensor placement and a matching network alert are unverified.

## All tracks

| Track | Evidence to look for | Published cases |
| --- | --- | --- |
| [Web](01-web-exploitation/README.md) | HTTP requests, responses and access logs. | [6 investigations](#web-investigations) |
| [Network](02-network-exploitation/README.md) | Network discovery and authentication activity across exposed services. | [7 investigations](#network-investigations) |
| [Host](03-host-exploitation/README.md) | Windows and Linux process, privilege and task activity. | [6 investigations](#host-investigations) |
| [Active Directory](04-ad-exploitation/README.md) | Domain authentication, identity changes and access across Windows hosts. | [3 investigations](#active-directory-investigations) |

Twenty-two of 29 training exercises documented. Each published case keeps its evidence, detection examples and validation notes together.

Vamsi Krishna (VK) · B.Tech CSE · Independent portfolio based on my CyberWarFare Labs CPTA V2 studies.
