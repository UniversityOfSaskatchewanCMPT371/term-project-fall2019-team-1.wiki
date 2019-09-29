## **Links:**
* https://linuxize.com/post/how-to-install-jenkins-on-ubuntu-18-04/
* https://blog.trackets.com/2014/05/17/ssh-tunnel-local-and-remote-port-forwarding-explained-with-examples.html

### **Set Up Jenkins**
1. Set up java:
   
    ```
    sudo apt-get update
    sudo apt install openjdk-8-jdk
    ```
2. Add Jenkins to Debian Directory:
   
   ```
   wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
   sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
   ```
3. Install jenkins:
   
   ```
   sudo apt update
   sudo apt install jenkins
   systemctl status jenkins
   ```

### **SSH Tunnel**
1. The following port forwards localhost:8080 on cmpt371g1.usask.ca to you machine's localhost:8080 through tuxworld.usask.ca.
   
   ```
   ssh -L 8080:cmpt371g1.usask.ca:8080 <NSID>@tuxworld.usask.ca
   ```
### **Setting Up Jenkins**
1. Find Jenkins admin password in /var/lib/jenkins/secrets/initialAdminPassword
2. Login and select recommended plugins
3. Set up initial admin user
4. Create all users through **Manage Jenkins**>**Manage Users**>Create User

### **Useful Jenkins Commands**
* `sudo service jenkins restart`
* `sudo service jenkins stop`
* `sudo service jenkins start`