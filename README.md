# Wordpress((Infrastructure As a Code)
 Wordpress is Most Popular open Souce blogging system and Content Management System which uses LAMP(Linux,Apache,MYSQL,PHP) stack  
# Wordpress Website Deployment Automatically with Vagrant Provisioning
This Vagrantfile is designed to automatically provision a virtual machine with a web server Apache2 and deploy a Wordpress website. The provisioning process is handled using a shell script embedded in the Vagrantfile.


## 📋 Prerequisites
 Tool are Required to be installed on host machine:
- Vagrant (VM Automation tool) 
- Oracle Virtual Box (hypervisor) with box Ubuntu/Jammy64
- Internet connection (to download base box and website templates)
- Git bash (CLI(Command line Interface) in Windows which let us use Unix/Linux like commands)
---
## Features

The provisioning part of VM performs the following tasks automatically:

1. install Dependencies
2. Install WordPress
3. Configure Apache for WordPres
4. Configure database
5. Configure WordPress to connect to the database
6. Restart Mysql and Apache2 service



---
## 🌐 Access the Websites
- **WordPress:** [http://192.168.56.30]
---
## 🛑 Stopping and Removing the VM
Stop the VM:
```bash
vagrant halt
```
Destroy the VM:
```bash
vagrant destroy
```
