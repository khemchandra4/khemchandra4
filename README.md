# Khemchandra Chaudhari

**L1 Cloud Engineer** · [Microsoft Certified: Security Operations Analyst Associate (SC-200)](https://learn.microsoft.com/en-in/users/khemchandrachaudhari-9096/credentials/D9F56BEE432C69A6)

## About me

I’m Khemchandra, a cloud engineer with a particular interest in cybersecurity and the systems that underpin it.

Working with production infrastructure has shaped how I approach security. Understanding how a system is built, how its components interact and how it behaves under failure makes investigating unusual activity considerably more interesting.

My work spans cloud infrastructure, security investigations and platform engineering. I’m particularly interested in the problems that sit between these disciplines, where understanding the underlying technology matters as much as understanding the threat.

Outside work, I spend time exploring cloud security, digital forensics and both offensive and defensive security through independent projects and CTFs.

## Investigations

### [AWS CloudTrail and IAM](https://github.com/khemchandra4/aws-cloudtrail-iam-monitoring)

I configured a CloudWatch alarm for three failed console sign-ins in five minutes. In a [simulation](https://github.com/khemchandra4/security-investigations/tree/main/detections/console-login), two alerts met that threshold.

- **Closed.** Three users each failed once and confirmed their own attempts.
- **Escalated.** One account had three failures. Nine seconds after the window closed, a sign-in succeeded from the same address. The account owner disputed it.

I also reviewed a test user’s S3 permissions and narrowed the inline policy to object reads and writes in one bucket.

### [VPC Flow Logs and Athena](https://github.com/khemchandra4/aws-vpc-flow-logs-athena)

I grouped rejected traffic by source and destination in Athena. One pair accounted for **204 flow records across 100 ports**. Counting distinct ports helped me distinguish a sweep from repeated attempts against one service. [Replay the six queries locally on synthetic data](https://github.com/khemchandra4/aws-vpc-flow-logs-athena/blob/main/03_replay.py).

### [Hack The Box investigations](https://github.com/khemchandra4/security-investigations)

- [Cap](https://github.com/khemchandra4/security-investigations/blob/main/cases/cap.md) · I traced two FTP completion replies to directory listings in Wireshark. The file request failed, but the login had already exposed a password in cleartext.
- [Vantage](https://github.com/khemchandra4/security-investigations/blob/main/writeups/vantage.md) · I reassembled a 2,855-byte CSV from two TCP segments and recovered all 50 data rows.
- [Logging](https://github.com/khemchandra4/security-investigations/blob/main/writeups/logging-ad.md) · I followed nested Active Directory groups to find the three distinct users behind eight membership entries.

## Experience

**Leapswitch Networks** · L1 Cloud Engineer, previously Cloud Engineer Intern

I investigate reports of suspicious activity and help customers secure access to their systems. I troubleshoot compute, storage and networking issues in Linux and OpenStack environments and work with infrastructure teams on recovery.

I also test cloud services and suggest ways to make permissions clearer and catch configuration mistakes before deployment.

## Technical skills

| Area | Tools and experience |
| --- | --- |
| Security labs | Wireshark, AWS CloudTrail, CloudWatch, IAM, Athena, SQL and Python |
| Security operations | Exposure to security monitoring, endpoint protection and incident response |
| Infrastructure | Linux and OpenStack, with exposure to GPU infrastructure, storage and live kernel patching with ReadyKernel |
| Networking | Packet analysis, VPN connectivity, WireGuard and IPsec |

## Additional training

- AWS Cloud Practitioner Essentials
- Introduction to Splunk Security Essentials
- Introduction to Cybersecurity — Cisco Networking Academy
- Cybersecurity Analyst Job Simulation — TCS via Forage

## Connect

[LinkedIn](https://www.linkedin.com/in/khemchandra-chaudhari/) · [Portfolio website](https://my-portfolio-rosy-chi.vercel.app) · [X](https://x.com/Khemchandra04)
