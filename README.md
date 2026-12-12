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

<h3>1. Intake: a user reports a problem</h3>
<p>
<img src="images/01-ticket-queue.png" height="80%" width="80%" alt="osTicket open queue showing ticket 632587 from karen"/>
</p>
<p>
The end user Karen submitted ticket <b>#632587</b>. Her subject was about an Adobe upgrade, but her message said the real problem: she could not log into the online banking system, and neither could the other tellers at her branch. In real life, tickets also come in by phone, email, chat or someone stopping by your desk. Even quick fixes should get a ticket, because the data helps measure the help desk's work.
</p>
<br />

<h3>2. Assignment: setting priority, department and SLA</h3>
<p>
<img src="images/02-ticket-properties.png" height="80%" width="80%" alt="Ticket 632587 properties: Emergency priority, SysAdmins department, Sev-A SLA"/>
</p>
<p>
As the help desk agent John, I called Karen to confirm that every teller was affected. A full banking outage is business-critical, so I raised the priority from Normal to <b>Emergency</b>, set the SLA to <b>Sev-A</b> (1 hour, 24/7), chose the help topic <b>Business Critical Outage</b>, and moved the ticket to the <b>SysAdmins</b> department.
</p>
<br />

<h3>3. Working the issue: escalation to SysAdmins</h3>
<p>
<img src="images/03-ticket-updates.png" height="80%" width="80%" alt="Ticket thread: John assigns to Jane and transfers to SysAdmins; Jane posts updates"/>
</p>
<p>
John assigned the ticket to Jane in SysAdmins. Once it moved to SysAdmins, John could no longer see or change it, which shows how departments control access. Jane found that the online banking back-end server had been restarted by accident during business hours because of a configuration issue. She restarted it and posted that online banking was back up. Each update is emailed to the user so they can reply.
</p>
<br />

<h3>4. Resolution</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Resolved ticket"/>
</p>
<!-- SCREENSHOT TO ADD: the ticket set to Resolved/Closed -->
<p>
The last stage is to confirm with Karen that she can log in again, then set the ticket to <b>Resolved</b> so it closes out the full lifecycle from intake to resolution.
</p>
<br />
