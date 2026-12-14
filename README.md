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
