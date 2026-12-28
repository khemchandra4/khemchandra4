# Khemchandra

I work in cloud infrastructure support. In my security labs, I use packet captures, Linux logs and AWS events to reconstruct what happened after an alert.

## Three investigations

**[Did the FTP download succeed?](https://github.com/khemchandra4/security-investigations/blob/main/cases/cap.md)**

The login worked, and the server sent two completion replies. In Wireshark, I matched both replies to directory listings. The actual file request failed. The password had already crossed the network in cleartext.

**[Was one host scanning another?](https://github.com/khemchandra4/aws-vpc-flow-logs-athena)**

I used Athena to group rejected VPC traffic by source and destination. One pair accounted for **204 records across 100 ports**. Counting ports separated a sweep from repeated attempts against a single service. I included [six Athena queries](https://github.com/khemchandra4/aws-vpc-flow-logs-athena/blob/main/05_detection_queries.sql) and a [local replay](https://github.com/khemchandra4/aws-vpc-flow-logs-athena/blob/main/03_replay.py) with synthetic data.

**[When do three failed sign-ins warrant escalation?](https://github.com/khemchandra4/aws-cloudtrail-iam-monitoring)**

I built a CloudWatch alarm that counts failed console sign-ins over five minutes. In a [simulated investigation](https://github.com/khemchandra4/security-investigations/blob/main/cases/aws-console.md), the decisive event came nine seconds after the window closed. A sign-in succeeded from the same address, and the account owner disputed it.

## More casework

- [Vantage](https://github.com/khemchandra4/security-investigations/blob/main/writeups/vantage.md) — I matched traffic across two captures and reassembled a CSV response split across TCP segments.
- [Logging](https://github.com/khemchandra4/security-investigations/blob/main/writeups/logging-ad.md) — I followed nested Active Directory groups to find the three users behind eight membership entries.
- [All security investigations](https://github.com/khemchandra4/security-investigations) — Hack The Box machines, forensic investigations and cloud monitoring exercises.
