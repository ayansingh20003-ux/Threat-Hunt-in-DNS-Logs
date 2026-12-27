Top 20 most-requested domains
Counts below are after removing exact duplicate log lines.
Rank	Domain	Queries
1	ghatpath.example	24,650
2	gcl.internal	21,992
3	fastcdn.example	17,479
4	avshield.example	10,326
5	officecloud.example	8,642
6	jobsbatmya360.example	4,232
7	typeface.example	3,705
8	gaonportal.example	2,000
9	osvendor.example	1,564
10	cdn-mirror-sync.example	1,562
11	browsercorp.example	1,549
12	camvault.example	1,456
13	hoteltools.example	1,351
14	osupdates.example	1,115
15	cloudsync-backup.example	1,063
16	lodgestore.example	991
17	rasoi-club.example	782
18	sahyapay.example	744
19	yogakatta.example	661
20	paysetu.example	600



Top 10 devices making DNS requests
Rank	Device	Queries
1	BGM-CTR-02	3,123
2	HQ-LT-ACC07	2,812
3	HQ-CC-11	2,121
4	HQ-SRV-BKG01	2,118
5	HQ-SRV-BKG02	2,108
6	HQ-CC-20	2,060
7	HQ-CC-17	2,035
8	HQ-CC-13	2,021
9	HQ-CC-08	1,995
10	HQ-CC-02	1,994



Removing known company services
I compared the DNS requests against network/known_services.csv and removed the listed company-approved service domains.
Further investigation required
- 442 unlisted registered domains remain.
- They account for 25,601 DNS queries.
- The most interesting domains are:
Domain	Queries	Observation
jobsbatmya360.example	4,232	High-volume external requests
gaonportal.example	2,000	Unlisted service
cdn-mirror-sync.example	1,562	Repeated requests from BGM-CTR-02
hoteltools.example	1,351	Unlisted service
cloudsync-backup.example	1,063	Suspicious TXT-query activity from HQ-SRV-RPT01
lodgestore.example	991	Unlisted service
rasoi-club.example	782	Unlisted service
sahyapay.example	744	New payment partner
yogakatta.example	661	Unlisted service
tax-world.example	535	Unlisted service
Important: An unlisted domain is not automatically malicious. For example, sahyapay.example is explained by the change log entry CHG-2026-118, which introduced the new payment partner.
 \


 Final finding – Possible DNS data exfiltration
Finding H3 – DNS tunnelling


Device: HQ-SRV-RPT01

Device type: Reporting server

IP address: 10.10.5.21

Suspicious domain: cloudsync-backup.example

Date: 21 November 2026

Time: 01:12:03–02:35:17 IST

TXT queries: 1,062

Decoded data: 74,217 bytes