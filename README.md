# Complete-CI-CD-Automation-Project-using-jenkins

In this project, I designed and implemented a complete CI/CD automation pipeline using Jenkins, Ansible, GitHub, and Apache Web Server. I deployed a multi-server architecture where Jenkins acted as the CI orchestrator, Ansible handled configuration management and deployments, and Apache served the final application. I configured secure SSH connectivity between all servers, integrated GitHub with Jenkins to automatically detect code changes, and created an Ansible playbook to deploy the updated HTML application to the web server. With this setup, any change pushed to GitHub triggers Jenkins to run the pipeline, execute the Ansible playbook, and automatically update the live website. This project demonstrates my ability to build end-to-end automation, manage multi-server environments, and implement real-world DevOps practices for continuous integration and continuous deployment.

AIM:
*Cloning HTML file from GitHub to Jenkins-server building job using Ansible and deploying HTML file to remote web-server, A Complete CI/CD Automation Project. *
STEPS:
1. Launch 3 Servers (Linux)

Jenkins-server - t2.small
Ansible-server - t2.micro
Web-server (Apache) - t2.micro
2. Connect all 3 servers with terminal

Change hostname of all three servers unsing for easy identification of servers. as following =

hostnamectl set-hostname jenkins-server
bash
3. Enable Password Authentication on all 3 servers and set password

passwd root
now enable password authentication on all 3 servers uncomment permit root login to yes and Passwordauthentication yes (save file)

nano /etc/ssh/sshd_config
4. Now to connect all 3 servers with ssh, generate key generate key on Jenkins-server and on Ansible-server so Jenkins server will connected to Ansible-server and Ansible-server will be connected to Web-server

#do this on jenkins-server
ssh-keygen
#do this on Jenkins server
ssh-copy-id root@private ip of Ansible-server
#do this on ansible-server
ssh-keygen
#do this on ansible server
ssh-copy-id root@private ip of web-server
5. Install Java-17, Git and jenkins on jenkins-server

sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
yum install fontconfig java-17-openjdk
yum install jenkins -y
yum install git -y
6. On Ansible Server install epel (package manager) and Ansible

amazon-linux-extras install epel -y
# OR
sudo yum install python3-pip -y
yum install ansible -y
#OR
sudo pip3 install ansible
7. on web server install apache (httpd)

yum install httpd -y
8. start services of Jenkins and Apache on their servers

systemctl start jenkins
systemctl enable jenkins
systemctl status jenkins
systemctl start httpd
systemctl enable httpd
systemctl status httpd
9. Launch Jenkins Dashboard on browser using their public ip on port number 8080 and configure it and install publish over ssh plugin

10. Login to GitHub account and create one repository on that repository create one Index.html file 11. Go to Ansible-server and In the hosts file add webservers private ip

nano /etc/ansible/hosts
[webserver]
private ip
12. Now we have to write ansible-playbook in ansible-server

mkdir sourcecode
cd sourcecode
nano deplyment.yml
---
- name: CopyFile from source and deploy on Destination
  hosts: webserver
  tasks:
    - name: copy index.html to destination
      copy:
         src: /opt/index.html
         dest: /var/www/html/index.html
13. Go to jenkins dashboard --> create job (freestyle job) --> Go to configuration - enter github url in the git section --> set poll scm to [ H/2 * * * * ] for every 2 min check

14. Go to manage jenkins -> system configuration --> publish over ssh-section

add
Name = Jenkins
Hostname = Private ip of jenkins
Username = root
Advanced settings -> add password of jenkins
( do the same for Ansible and add ansible configuration )
15. Back to job-configuration --> go to build section --> select send artifacts over ssh --> select jenkins --> in the exec command section enter

ansible-playbook /home/ec2-user/sourcecode/deployment.yml
16. now build again --> if success, copy public ip of webserver and paste on browser, you should see your application !!
