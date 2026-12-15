# Google-Cloud-Home-Lab

Google Cloud Home Lab

Created and managed Google Cloud Compute Engine virtual machines.
Connected securely using SSH.
Performed Linux administration and system health checks.
Configured firewall rules and network access.
Gained hands-on experience with GCP infrastructure and cloud operations.

Step 2: Create a Project
Click the project dropdown at the top.
Select New Project.
Name it:
cloud-support-lab

Click Create.
Step 3: Enable Compute Engine
Search for Compute Engine.
Open Compute Engine.
Click Enable API if prompted.
Wait a few minutes for setup to finish.
Step 4: Create Your VM
Go to Compute Engine → VM Instances
Click Create Instance

Use these settings:

Name

linux-vm-01


Region Choose:

australia-southeast1 (Sydney)


Machine Configuration

e2-micro


(This is suitable for learning and often eligible for free usage.)

Operating System

Ubuntu 22.04 LTS


Firewall Tick:

✅ Allow HTTP Traffic

✅ Allow HTTPS Traffic

Step 5: Create

Click Create

Wait about 1 minute.

You should then see:

linux-vm-01
Running
External IP
Internal IP

Step 6: Connect via SSH

Click:

SSH


beside the VM.

A browser terminal will open.

Run:

hostname

Then:

whoami

Then:

pwd

You should see your Linux server responding.

Step 7: Basic Support Engineer Checks

Run:

uptime
df -h
free -h
ip addr

These are common commands used by Cloud Support Engineers and System Administrators.


========================
Find your VM's External IP:

Compute Engine
VM Instances
Copy External IP

Open in browser:

http://YOUR_EXTERNAL_IP

You should see:

Apache2 Ubuntu Default Page
Support Scenario #1

Pretend a customer says:

"Website is unavailable."

As an L1 Support Engineer, you would check:

sudo systemctl status apache2

If stopped:

sudo systemctl start apache2

Check:

sudo systemctl status apache2
Support Scenario #2

Check Logs

sudo journalctl -u apache2

This is similar to reviewing logs and alarms in your Tait SMC role before escalation.
==================================
What You Just Learned
This is a real Cloud Support troubleshooting workflow:

Verify source VM ✅
Verify destination VM ✅
Verify IP addressing ✅
Verify subnet ✅
Verify VPC ✅
Check firewall rules 🔍
Test connectivity again
This is exactly the type of network diagnosis that comes up in Cloud Support Engineer interviews.

After you create the firewall rule, tell me whether the ping starts working or whether you're still getting 100% packet loss.






ping starts working
Excellent work, Pooja! 🎉

You just completed your first cloud networking troubleshooting exercise.

What happened?
Problem:

VM3 could ping 8.8.8.8 ✅
VM3 could not ping VM2 (10.10.1.3) ❌
Investigation
You verified:

✅ VM2 and VM3 were running
✅ Same VPC (support-lab-vpc)
✅ Same subnet (support-subnet)
✅ Correct internal IP addresses
✅ Internet connectivity worked

Then you discovered:

🚨 Missing firewall rule for internal traffic

Resolution
You created an ingress firewall rule allowing:



Source: 10.10.1.0/24
Protocols: ICMP, TCP, UDP
After that:

✅ VM-to-VM communication worked

This is interview-worthy experience
You can now genuinely say:

In my Google Cloud home lab, I created a custom VPC and subnet, deployed multiple Linux virtual machines, diagnosed VM-to-VM connectivity issues, identified a missing firewall rule, and restored communication by configuring the appropriate ingress rules.

Add this to your CV

Google Cloud Home Lab

Created and managed Google Compute Engine virtual machines.
Designed a custom VPC and subnet architecture.
Configured ingress firewall rules for internal communication.
Performed network connectivity testing using ICMP (ping).
Troubleshot VM-to-VM communication issues and resolved firewall-related connectivity problems.
Gained hands-on experience with cloud networking, Linux administration, and infrastructure troubleshooting.
============================================


how to understand alert is triggered or not on monitoring dashboard or on shell
Great question. As a Support Engineer, you usually confirm an alert from both the monitoring tool and the server.

1. Monitoring Dashboard (Like Icinga/Entuity/TrueSight)
Go to:



Monitoring → Alerting
When the threshold is breached, you'll see something like:



Incident Open
CPU Utilization > 50%
Resource: linux-vm-01
State: Firing
This is the equivalent of receiving an alert in a NOC monitoring system.

You can also check:



Monitoring → Alerting → Incidents
to see:

Open incidents
Affected VM
Time triggered
Current status
2. Dashboard Graph
Go to:



Monitoring → Dashboards
and look at the CPU chart.

If your stress command is running:



stress --cpu 2 --timeout 300
you should see CPU jump from maybe:



5%
to



60-100%
depending on the VM size.

That confirms the alert condition is real.

3. Verify on the VM (Shell)
Run:



top
You'll see CPU being consumed by:



stress
Example:



PID USER  %CPU COMMAND
1234 root 99   stress
Or:



uptime
You'll see load averages increase.

How a Real L1 Analyst Works
When an alert arrives:

Alert


High CPU Alert
Initial Checks


top


uptime


free -h
Verify Alert
Check Monitoring dashboard.

Assess Impact
Is service down?
Is website accessible?
Are users affected?
Escalate
If CPU remains high:

"CPU utilisation exceeded threshold on linux-vm-01. Verified through Cloud Monitoring dashboard and server-side checks. Stress process consuming CPU resources. Further investigation required."

Quick Test
Before creating an alert, run:



top
Take note of CPU usage.

Then in another SSH session run:



stress --cpu 2 --timeout 300
Refresh the Monitoring dashboard every minute.

You should see:

CPU graph rise 📈
Alert change to Firing/Open
top showing the stress process consuming CPU
This is very similar to how you used monitoring tools at Tait, except now you're also administering the underlying server.






{1F604701-DC97-4CB6-ABB8-754847A02F63}.png
{F6ACCFEB-77B5-46B1-A33C-A58DB2470D91}.png
no alert can see
You're very close, Pooja. 👍

Looking at your screenshot, I can see:



stress --cpu 2 --timeout 300
is running, but the top output you showed was taken before the CPU load actually started. The CPU column only shows a few percent usage.

Also, Google Cloud Monitoring typically takes 2-5 minutes to collect and evaluate metrics before opening an incident.

Let's verify the CPU is actually high
Open a second SSH window to the same VM while the stress command is running.

Run:



top
or:



uptime
You should see a much higher load average than before.

Check CPU in Metrics Explorer
Go to:



Monitoring → Metrics Explorer
Select:



VM Instance
Metric:



CPU Utilization
Filter by:



linux-vm-01
Do you see the graph rising above your threshold (50%)?

Check the Alert Policy
Click:



Alert Policies → View All
Open your policy and verify:

Resource


VM Instance
Metric


CPU Utilization
Threshold


Above 50%
Duration


5 minutes
Faster Test
For lab purposes, edit the policy:

Change:



50%
to



20%
and



5 minutes
to



1 minute
Then run:



stress --cpu 4 --timeout 180
This should trigger much faster.

Real-World Learning
What's happening here is exactly what happens in enterprise monitoring:

Event occurs.
Metric is collected.
Monitoring backend processes data.
Threshold is evaluated.
Incident is opened.
There's always a delay between the problem and the alert firing.

Quick check
Can you show me a screenshot of:

The Alert Policy configuration, or
Tell me exactly what threshold and duration you configured?
That will tell us whether the policy is waiting for more CPU usage or more time before it fires. 🚀






yes I see graph rising above threshold 50%
Excellent! 🎉

If the graph is showing CPU Utilisation above 50%, then your monitoring is working correctly.

The reason the alert may still show:



Alerts firing: 0
is usually one of these:

1. Duration hasn't been met yet
If your policy says:



CPU > 50% for 5 minutes
then the CPU must stay above 50% continuously for the full 5 minutes before GCP opens an incident.

This is common in real environments to avoid false alarms.

2. Metric collection delay
Cloud Monitoring normally takes a few minutes to:

Collect the metric
Evaluate the condition
Create the incident
Unlike top, monitoring isn't real-time.

Let's Investigate Like an SMC Analyst
You already have evidence:

Alert symptom
High CPU usage observed.

Validation
On server:



top
CPU load increased.

On monitoring dashboard:



CPU Utilisation > 50%
Graph confirms threshold breach.

Root Cause


stress --cpu 2 --timeout 300
Artificial CPU load generated.

Resolution
After 5 minutes:



stress
stops automatically.

CPU returns to normal.

Incident should auto-close shortly afterwards.

This is now a complete cloud monitoring scenario
You can genuinely describe this in interviews:

I configured Google Cloud Monitoring, created a CPU utilisation alert policy, generated high CPU usage using the Linux stress utility, monitored resource usage through dashboards, investigated the alert condition using server-side tools such as top, identified the source of the high CPU consumption, and verified recovery after the load was removed.

That sounds very similar to your Tait monitoring experience, except now you also manage the infrastructure.

