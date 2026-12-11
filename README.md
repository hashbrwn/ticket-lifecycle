<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Ticket Lifecycle: Intake Through Resolution</h1>
This tutorial outlines the lifecycle of a ticket from intake to resolution within the open-source help desk ticketing system osTicket.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10 (21H2)

<h2>Ticket Lifecycle Stages</h2>

- Intake
- Assignment and Communication
- Working the Issue
- Resolution

<h2>Lifecycle Stages</h2>

<h3>1. Intake: a user creates a ticket</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Creating a ticket as an end user"/>
</p>
<!-- SCREENSHOT TO ADD: the end-user portal with the "entire mobile/online banking system is down" ticket -->
<p>
From the end-user portal (<code>http://localhost/osTicket</code>), I created a ticket as a user reporting that the <b>entire mobile/online banking system is down</b>. In real life, tickets also come in by phone, email, chat or someone stopping by your desk. Even quick fixes should get a ticket, because the data helps measure the help desk's work.
</p>
<br />

<h3>2. Assignment: setting priority, department and SLA</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Ticket properties"/>
</p>
<!-- SCREENSHOT TO ADD: the ticket's properties (Priority, Department, SLA, Assigned To) -->
<p>
As the agent John, I reviewed the ticket's priority, department, SLA and assignee. A full banking outage is business-critical, so I set it to <b>Sev-A</b> (1 hour, 24/7) and moved it to the Online Banking department. After escalation, John could no longer see or change the ticket, which shows how departments control access.
</p>
<br />

<h3>3. Working the issue: escalated ticket</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Working the escalated ticket"/>
</p>
<!-- SCREENSHOT TO ADD: the escalated ticket being worked as Jane -->
<p>
I logged in as Jane (SysAdmins) to work the escalated outage ticket through to completion, adding updates as the issue was worked. In most ticketing systems, each update is emailed to the user so they can reply.
</p>
<br />

<h3>4. Lower-priority tickets</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Sev-B tickets"/>
</p>
<!-- SCREENSHOT TO ADD: the ticket list showing the Adobe and CFO laptop tickets -->
<p>
I created two more tickets as an end user: <b>accounting department needs Adobe upgrade, broken</b> and <b>CFO's laptop will no longer turn on</b>. Both were set to <b>Sev-B</b> (4 hours, 24/7) and the Support department, and John worked them to completion.
</p>
<br />

<h3>5. Resolution</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Resolved tickets"/>
</p>
<!-- SCREENSHOT TO ADD: the closed/resolved tickets list -->
<p>
To view the escalated ticket from the agent side, I gave myself view access to SysAdmins in the Admin Panel. I then resolved all of the tickets, closing out the full lifecycle from intake to resolution.
</p>
<br />
