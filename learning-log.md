# Learning Log 

## 2026-12-13-Notes 

**Virtual machines and hypervisors**
- A **virtual machine (VM)** is a computer running inside another computer.
- A **hypervisor** creates and runs VMs, and shares the physical resources (CPU, RAM, disk) between them.

| | **Type 1: bare metal** | **Type 2: hosted** |
|---|---|---|
| Layers | Hardware → Hypervisor → VMs | Hardware → Host OS → Hypervisor → VMs |
| Examples | VMware ESXi, Microsoft Hyper-V, KVM, Citrix XenServer, **AWS Nitro** (what runs EC2) | VMware Workstation, VirtualBox |
| Pros | High performance, dedicated resources, better security, full control | Easy to install, good for laptops and learning |
| Cons | Harder to learn, slower to set up, limited by one machine's hardware  | Slower, less secure, depends on the host OS, limited performance |
| Used for | Data centres and enterprises | Personal and dev use |

On "limited scaling": one bare-metal server is limited by its own hardware, but enterprises scale by clustering many of them. That's exactly how AWS runs millions of EC2 instances on Nitro.

**Creating an EC2 instance**
- A **key pair** has two halves : the **private key** (`.pem` file) stays on your laptop, and the **public key** goes on the VM. The two must match to log in.
- A **security group** (under Network settings) is a **virtual firewall**. It decides which ports are open, such as 22 for SSH and 80 for HTTP.

**Linux command structure:** `command -option argument`, for example `ls -l /home`
- Commands are lowercase.
- Options usually start with `-`.

**Basic commands**

| Command | What it does |
|---|---|
| `pwd` | Shows the folder you're in, e.g. `/home/ec2-user` |
| `mkdir name` | Creates a directory |
| `ls` | Lists files |
| `ls -l` / `ll` | Lists **details**: permissions, owner, size and date  (not the number of directories) |
| `ls -la` | Same, plus hidden files (names starting with `.`) |
| `touch file` | Creates an empty file, or updates the timestamp of an existing one |
| `cd folder` | Changes directory |
| `cd ..` | Goes up one level |
| `cd` | Goes to your **home** directory (`cd /` goes to the root, `/`) |
| `clear` | Clears the screen |
| `sudo su -` | Switches to the **root** (admin) user. `sudo` means "superuser do" |

How to tell files from folders in `ls -l`: a line starting with `d` (like `drwxr-xr-x`) is a directory, and a line starting with `-` is a file.

**Packages and services**
- A **package** is ready-made software you install, for example `nginx`. Installing it gives you a **service**, a program that runs in the background.
- A **package manager** is the tool that installs, updates and removes packages, and pulls in anything they depend on.

| Distro family | Package manager |
|---|---|
| Red Hat, CentOS, **Amazon Linux** | `dnf` (newer) or `yum` ("Yellowdog Updater, Modified") |
| Ubuntu, Debian (your WSL) | `apt` |

- Service actions with `systemctl`: `start`, `stop`, `restart`, `status`, `enable`, `disable`.
- **`enable`** means "**start automatically every time the server boots**". It isn't about stopping updates. `disable` turns that off.

# Task 1: Install nginx on EC2 

**Task (from lecturer):** Install the nginx package, start the service, enable it, and check the status.

**Refer to the ec2-nginx-task1 folder for the steps and screenshots**


