# Khemchandra Chaudhari

**Cloud Engineer · Microsoft Certified: Security Operations Analyst Associate (SC-200)**

I work in cloud infrastructure support and focus on security operations. In my labs, I investigate suspicious sign-ins, trace network activity and document why I closed or escalated an alert.

## Featured investigations

### [AWS CloudTrail and IAM](https://github.com/khemchandra4/aws-cloudtrail-iam-monitoring) · Same alarm, two decisions

I configured a CloudWatch alarm for three failed console sign-ins in five minutes. I also narrowed a test user's inline S3 policy to object reads and writes in one bucket.

In a [simulated investigation](https://github.com/khemchandra4/security-investigations/tree/main/detections/console-login), two alerts met the same threshold.

- **Closed as expected activity.** Three users each failed once and confirmed their own attempts.
- **Escalated as suspected account compromise.** One account had three failures. Nine seconds after the window closed, a sign-in succeeded from the same address. The account owner disputed it.

### [VPC Flow Logs and Athena](https://github.com/khemchandra4/aws-vpc-flow-logs-athena) · Finding a port sweep

I grouped rejected traffic by source and destination in Athena. One pair accounted for **204 flow records across 100 ports**. Counting distinct ports helped me separate a sweep from repeated attempts against one service. You can [run all six queries locally](https://github.com/khemchandra4/aws-vpc-flow-logs-athena/blob/main/03_replay.py) on synthetic data.

### [Security investigations](https://github.com/khemchandra4/security-investigations) · Reading the packets behind a login

In [Cap](https://github.com/khemchandra4/security-investigations/blob/main/cases/cap.md), the FTP server sent two completion replies after a successful login. I matched both replies to directory listings in Wireshark. The file request failed, but the password had already crossed the network in cleartext.

## Professional experience

I help customers troubleshoot Linux and OpenStack issues, including VM connectivity, backups and recovery. My role gives me exposure to security monitoring and incident response. I also compare cloud dashboard behavior with API responses and retest fixes.

## Technical skills

| Area | Tools and experience |
| --- | --- |
| Security labs | Wireshark, CloudTrail, CloudWatch, IAM, Python and SQL |
| Infrastructure | Linux and OpenStack, with exposure to GPU infrastructure, storage and live kernel patching with ReadyKernel |
| Networking | Packet analysis, VPN connectivity, WireGuard and IPsec |

## More casework

- [Vantage](https://github.com/khemchandra4/security-investigations/blob/main/writeups/vantage.md) · I matched 48 distinct TCP segment signatures across two captures and reassembled a CSV response split between packets.
- [Logging](https://github.com/khemchandra4/security-investigations/blob/main/writeups/logging-ad.md) · I followed nested Active Directory groups to find the three distinct users behind eight membership entries.

## Additional training

- AWS Cloud Practitioner Essentials
- Introduction to Splunk Security Essentials
- Introduction to Cybersecurity — Cisco Networking Academy
- Cybersecurity Analyst Job Simulation — TCS via Forage

## Connect

[LinkedIn](https://www.linkedin.com/in/khemchandra-chaudhari/) · [Portfolio website](https://my-portfolio-rosy-chi.vercel.app) · [X](https://x.com/Khemchandra04)
