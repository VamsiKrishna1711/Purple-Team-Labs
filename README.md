# Purple Team Labs

I investigate what defenders can see during authorized security exercises. Each case connects a user action to the telemetry it leaves behind and explains how far that evidence supports a conclusion.

**Start with [Directory traversal](01-web-exploitation/1.1-directory-traversal/README.md).** A web request for a Linux account file returned HTTP 200. Wazuh classified the request as a traversal attempt. The case follows the recorded event back to its rule and examines what would establish whether the application actually returned the file.

**Follow up with [Encoded directory traversal](01-web-exploitation/1.2-encoded-directory-traversal/README.md).** The second investigation uses the response body to confirm file disclosure and follows the encoded request from an archived event to a Wazuh alert on replay.

## Lab architecture

Both web cases have two visibility paths. The web access log supplies the event opened in Elastic. The network side shows the IDS policy available for inspecting HTTP traffic.

```mermaid
flowchart TD
    client["Lab client · Burp Suite"] -->|HTTP request| web["Web application"]
    web -->|Records request and status| log["Web access log"]
    log -->|Decode and classify| wazuh["Wazuh"]
    wazuh -->|Indexed event| elastic["Elastic Discover"]
    policy["IDSTower · enabled policy"] -.->|Configures HTTP inspection| ids["Network IDS"]
    client -.->|HTTP traffic in scope| ids
```

Solid arrows trace the application logging path. Dotted arrows show the logical scope of the IDS policy. Sensor placement and a matching network alert are unverified.

## Investigations

| Track | Evidence to look for | Published cases |
| --- | --- | --- |
| [Web](01-web-exploitation/README.md) | HTTP requests, web access logs and application-layer detections. | [Directory traversal](01-web-exploitation/1.1-directory-traversal/README.md) · [Encoded directory traversal](01-web-exploitation/1.2-encoded-directory-traversal/README.md) |
| [Network](02-network-exploitation/README.md) | Network discovery and authentication activity across exposed services. | Planned |
| [Host](03-host-exploitation/README.md) | Windows and Linux process, privilege and task activity. | Planned |
| [Active Directory](04-ad-exploitation/README.md) | Domain authentication, identity changes and access across Windows hosts. | Planned |

Two of 29 training exercises documented. Each published case keeps its evidence, detection examples and validation notes together.

Vamsi Krishna (VK) · B.Tech CSE · Independent portfolio based on my CyberWarFare Labs CPTA V2 studies.
