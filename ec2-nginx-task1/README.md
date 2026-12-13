# Task 1: Install and run nginx on AWS EC2

**Task (from lecturer):** Install the nginx package, start the service, enable it, and check its status.

| | |
|---|---|
| **Date** | 13 December 2026 |
| **Cloud** | AWS EC2, region eu-north-1 (Stockholm) |
| **OS** | Amazon Linux 2023 |
| **Instance type** | t3.micro (2 vCPU, 1 GiB RAM) |
| **Result** | nginx 1.30.8 installed, running, enabled at boot, and reachable from the internet |

## Steps

### 1. Launched the EC2 instance

I launched one instance named `nginx-task1` with these settings:

- **AMI:** Amazon Linux 2023
- **Instance type:** t3.micro
- **Key pair:** `demo-keypair`
- **Storage:** default 8 GiB gp3 volume, deleted on termination
- **Auto-assign public IP:** enabled, so the server can be reached from the internet

![Launch settings](images/01-launch-settings.png)

### 2. Configured the security group (firewall)

The launch wizard created a new security group, `launch-wizard-3`, with these inbound rules:

| Port | Protocol | Source | Why |
|---|---|---|---|
| 22 | SSH | 0.0.0.0/0 | To connect to the instance with EC2 Instance Connect |
| 80 | HTTP | 0.0.0.0/0 | So a browser can reach nginx |
| 443 | HTTPS | 0.0.0.0/0 | Not needed for this task (nginx was not set up for HTTPS) |

![Security group](images/02-security-group.png)

### 3. Waited for the instance to be ready

I waited until the instance showed **Running** and **3/3 checks passed** before connecting.

![Instance running](images/03-instance-running.png)

### 4. Connected with EC2 Instance Connect

I chose **EC2 Instance Connect** in the browser, with the default username `ec2-user`.

![Connect method](images/04-connect-method.png)

![Connected to the instance](images/05-connected.png)

### 5. Installed nginx

I switched to the root user, then installed the package:

```bash
sudo su -
yum install nginx -y
```

`yum` installed nginx 1.30.8 and the 6 packages it depends on, and finished with **Complete!**

![nginx installed](images/06-install-nginx.png)

### 6. Started, enabled and checked the service

```bash
systemctl start nginx
systemctl enable nginx
systemctl status nginx
```

- `start` runs nginx now.
- `enable` makes nginx start automatically whenever the server boots. The output confirms it created the symlink in `multi-user.target.wants`.
- `status` shows **`active (running)`** and **`enabled`**, with one master process and two worker processes.

![nginx status](images/07-start-enable-status-nginx.png)

### 7. Tested nginx

**From inside the instance:**

```bash
curl localhost
```

This returned the HTML of the nginx welcome page.

![curl localhost](images/08-curl.png)

**From my own browser:** I opened `http://<public-ip>` and saw the **"Welcome to nginx!"** page. This confirmed that the instance, nginx and the security group rule for port 80 all work together.

![Welcome to nginx](images/09-browser.png)

### 8. Cleaned up

To avoid using up AWS credits, I terminated the instance once the task was done.

![Instance terminated](images/10-terminated.png)

## Problems I hit and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| `-bash: system: command not found` | I typed `system enable nginx` instead of `systemctl` | Reran it as `systemctl enable nginx` |
| On an earlier attempt, Session Manager said the instance was **"not connected"** | Session Manager needs an IAM role on the instance, which I had not set up | Connected with **EC2 Instance Connect** instead |
| Connecting failed while **Status check** said "Initializing" | The instance had not finished starting up | Waited until the checks passed, then connected |

## What I learnt

- An **EC2 instance** is a virtual machine in AWS. It runs on the AWS Nitro hypervisor, which is a Type 1 (bare-metal) hypervisor.
- A **security group** is a virtual firewall. Every port is blocked unless a rule opens it, and nginx only worked from the browser because port 80 was open.
- Installing a package needs root rights, either through `sudo su -` or by putting `sudo` before each command.
- **`systemctl start`** runs a service now, and **`systemctl enable`** makes it start automatically at boot.
- **Stop** keeps an instance and its disk, while **terminate** deletes it for good.