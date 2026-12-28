# Khemchandra Chaudhari

I'm a cloud engineer interested in security operations and incident response. I work in cloud infrastructure support and use my labs to investigate suspicious sign-ins, network traffic and host activity.

## What I work on

**Cybersecurity**

I support customers with cloud access issues. My role gives me exposure to security monitoring and incident response. In my labs, I use Wireshark, Linux logs and AWS events to reconstruct timelines.

**Cloud infrastructure**

I troubleshoot Linux and OpenStack environments, from virtual machine connectivity to backup and recovery. I also have exposure to GPU and storage infrastructure, WireGuard and IPsec VPNs, and live kernel patching with ReadyKernel.

**Platform engineering and operations**

I test cloud dashboard changes, compare what the interface shows with API responses and retest fixes. I'm especially interested in how a platform explains failed operations and helps users recover.

## Featured security projects

### [Security investigations](https://github.com/khemchandra4/security-investigations)

An FTP login succeeded and the server sent two completion replies. Did the file download? In [Cap](https://github.com/khemchandra4/security-investigations/blob/main/cases/cap.md), I matched both replies to directory listings. The file request failed, but the password had already crossed the network in cleartext.

- [Vantage](https://github.com/khemchandra4/security-investigations/blob/main/writeups/vantage.md) — I matched traffic across two captures and reassembled a CSV response split across TCP segments.
- [Logging](https://github.com/khemchandra4/security-investigations/blob/main/writeups/logging-ad.md) — I traced eight Active Directory group entries to three distinct users.

### [VPC Flow Logs and Athena](https://github.com/khemchandra4/aws-vpc-flow-logs-athena)

One source generated **204 rejected flow records across 100 destination ports** in my AWS lab. Counting ports helped distinguish a sweep from repeated attempts against a single service. The repo includes [six Athena queries](https://github.com/khemchandra4/aws-vpc-flow-logs-athena/blob/main/05_detection_queries.sql) and a [local SQLite replay](https://github.com/khemchandra4/aws-vpc-flow-logs-athena/blob/main/03_replay.py) with synthetic data.

### [CloudTrail sign-in monitoring and IAM](https://github.com/khemchandra4/aws-cloudtrail-iam-monitoring)

I configured a CloudWatch alarm for three failed console sign-ins in five minutes. In a [simulated investigation](https://github.com/khemchandra4/security-investigations/blob/main/cases/aws-console.md), the decisive event came nine seconds after the window closed. A sign-in succeeded from the same address, and the account owner disputed it.

## Other projects

- [Cloud alert replay](https://github.com/khemchandra4/security-investigations/tree/main/detections/console-login) — I used seven synthetic events to compare two alerts. The replay groups six failures into two windows and picks up the successful sign-in in the following window.
- [Python coursework](https://github.com/khemchandra4/email_scraper) — An early HTML parsing project using regular expressions to identify email patterns in page content.
- [Personal website](https://my-portfolio-rosy-chi.vercel.app) — A Next.js portfolio for my projects, work experience and training.

## Certification and training

**Microsoft Certified: Security Operations Analyst Associate (SC-200)**

- AWS Cloud Practitioner Essentials
- Introduction to Splunk Security Essentials
- Introduction to Cybersecurity — Cisco Networking Academy
- Cybersecurity Analyst Job Simulation — TCS via Forage

## Connect

[LinkedIn](https://www.linkedin.com/in/khemchandra-chaudhari/) · [Portfolio website](https://my-portfolio-rosy-chi.vercel.app) · [X](https://x.com/Khemchandra04)
