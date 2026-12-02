<img src="./assets/banner.svg" width="100%" alt="Xavier Lam, Information Security undergraduate at the Singapore Institute of Technology" />


[LinkedIn](https://linkedin.com/in/xavier-lam-jun-jie)

<p><picture>
  <source media="(max-width: 600px)" srcset="./assets/timeline-mobile.svg" />
  <img src="./assets/timeline.svg" width="100%" alt="Timeline: 2020 Singapore Polytechnic, Diploma in Infocomm Security; 2022 Raffles Medical Group, Cybersecurity engineer intern; 2022-23 OWASP Mimosa, Student developer, 3 PRs merged; 2023 Kyndryl, Deskside engineer, M365 migration; 2025 SIT, BEng Information Security, CCNA; 2026 CyberBlitz and UOB, CTF author, hackathon builder; now SOC-200 (OSDA), OSCP or CPTS next" />
</picture></p>

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/build-dark.svg" />
  <img src="./assets/build-light.svg" width="460" alt="Build: tools and features I shipped" />
</picture></p>

**[OWASP Mimosa](https://owasp.org/projects/mimosa)** &nbsp;<sub>Student developer, 2022 to 2023</sub><br />
Added the Cookie Muncher challenge and a quiz admin page with bulk CSV import to OWASP's secure coding trainer. Three pull requests merged into the project's development repository, which is private, so code samples are available on request.

**[UOB ATM cash replenishment](https://github.com/Xavierlamjunjie/AWS-UOB-hackathon-ATM)** &nbsp;<sub>UOB hackathon, 2026</sub><br />
UOB's operations team plans cash refills for about 350 ATMs across Singapore largely by hand. Refill too late and an ATM runs dry; refill too early and the bank pays for a wasted trip. My planner decides, the day before, whether each ATM needs a visit and in which vendor window: P0 overnight, P1 morning or P2 afternoon.

- Forecasts each ATM's demand, adjusting for paydays and public holidays, and projects when its cash will fall below the 25% threshold
- Enforces UOB's rules: at most 190 trips a day, one refill per ATM per day, a 65/25/10 P0/P1/P2 mix, and a forced refill on day 15
- Explains the decision for every ATM and exports a vendor-ready CSV before the 4:30pm cutoff
- Built in React with Recharts, running on synthetic data

<p><a href="https://github.com/Xavierlamjunjie/AWS-UOB-hackathon-ATM"><img src="./assets/uob-dashboard.png" width="100%" alt="UOB ATM cash replenishment planner: trips planned against the daily cap, priority mix, vendor workload by window, a network map of 350 ATMs and a per-ATM decision trace" /></a></p>

**[PhishFlow](https://github.com/Xavierlamjunjie/phishflow)** &nbsp;<sub>Personal project, 2026</sub><br />
A phishing-response playbook builder that replays a documented breach, Podesta 2016, against your playbook. The attacker's steps and your response steps run on the same case clock, so a correct verdict that arrives too late still loses.

- Lay out response steps as a node graph, each tagged with its NIST SP 800-61 phase and MITRE ATT&CK technique
- Every step is scored from evidence, not a script. The 2016 workflow, one IT reply with a free-text verdict, ends in BREACH. An improved playbook with header and URL analysis, a two-person verdict and containment ends in STOPPED, even after the user has clicked
- Optional AI triage through a locked-down local bridge to Claude Code: no API key, no tools and a schema-checked answer. The AI is advisory and a human verdict always decides
- React, React Flow and TypeScript, with 294 unit and 28 end-to-end tests. Case facts come from public reporting, and the timings are reconstructed and labelled as a simulation

<p><a href="https://github.com/Xavierlamjunjie/phishflow"><img src="./assets/phishflow.png" width="100%" alt="PhishFlow replaying the improved playbook in the assume-breach scenario: containment controls live at T+102 block the attacker's login at T+120, ending in STOPPED" /></a></p>

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/break-dark.svg" />
  <img src="./assets/break-light.svg" width="460" alt="Break: targets and challenges I attacked" />
</picture></p>

**Parcel 404: Lost in Transit** &nbsp;<sub>CTF author, CyberBlitz 2026</sub><br />
A Medium-Hard JWT web exploitation challenge, shipped with tiered hints and negative test cases.
<!-- Link the repo here once it is public. -->

**[XSScan](https://github.com/FYP-SP/XSScan-Windows)** &nbsp;<sub>Team lead, Singapore Polytechnic final-year project, 2022 to 2023</sub><br />
A static analysis tool that finds cross-site scripting bugs in JavaScript source code before it ships. I led a team of five to build it, with Windows and Linux versions.

- Upload a zipped project and XSScan builds a CodeQL database from it, then runs 10 custom queries covering reflected, stored, DOM and client-side XSS, unsafe HTML construction, unsafe jQuery calls, weak sanitisation, bad regex filters and code injection
- Parses the SARIF results into each finding's severity and full taint path, from the user input source to the dangerous sink, with file and line numbers
- React and Bootstrap front end, Node.js and Express back end, and MySQL to store projects and scan history

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/detect-dark.svg" />
  <img src="./assets/detect-light.svg" width="460" alt="Detect: telemetry I collect and investigate" />
</picture></p>

**Wazuh SIEM lab:** agents on DMZ web and DNS servers reporting to a Wazuh manager<br />
**Raffles Medical Group:** endpoint security reporting in Cortex XDR and Symantec Endpoint Protection<br />
**Elastic SIEM:** querying logs in Kibana with KQL

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/fix-dark.svg" />
  <img src="./assets/fix-light.svg" width="460" alt="Fix: systems I hardened" />
</picture></p>

**10+ servers** hardened to CIS Benchmarks during my internship at Raffles Medical Group<br />
**Layer 2 defences** on Cisco switches and ASA firewalls: MAC flooding, VLAN hopping, STP attacks, DHCP spoofing and ARP poisoning, each executed and then mitigated

<sub>CCNA 2025 &nbsp;/&nbsp; Top 10% on TryHackMe &nbsp;/&nbsp; Python, Java, JavaScript, React, Flask, SQL, Linux, AWS</sub>
