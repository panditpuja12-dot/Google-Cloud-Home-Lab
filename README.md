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
