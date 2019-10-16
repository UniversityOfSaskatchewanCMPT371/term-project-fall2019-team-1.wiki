## **Links:**
* https://jenkins.io/download/
* http://pinter.org/archives/3707
* https://git-scm.com/download/win


### **Set Up Jenkins**
1. Install Jenkins  2.190.1 for Windows. Unzip download and run installer.
2. Navigate to the Jenkins web portal on port 8080 (\<HostName\>:8080). You should encounter an initial admin setup login page. Navigate to the given file and login with generated password.
3. Once logged in, download the suggested plugins.
4. Once at at the "Create First Admin User" page, create initial user. Save login for future setup.
5. Once on the Jenkins home screen, plugins are needed to continue. The following plugins can be installed at **Manage Jenkins**>**Manage Plugins**>Available \:
  * Unity3d (1.3)
  * Dashboard View (2.12)
  * Git Parameter (0.9.11)
  * Role-based Authorization Strategy (2.15)
Once all the above are selected, select "*Download now and install after restart*". Select "*Restart Jenkins when installation is complete and no jobs are running*" at bottom if applicable.

6. Once Jenkins is rebooted, the next step involves create all users through **Manage Jenkins**>**Manage Users**>Create User. Currently all leads have admin accounts.
7. With all the users created, global security can be set up. Through **Manage Jenkins**>Configure Global Security select *Matrix-based security*. Set the following:
    * Anonymous Users:
      * Overall:Read ✅
      * Job:Read ✅
      * View:Read ✅
    * Authenticated Users:
      * Overall:Administer ✅

### **Set Up Git Authentication**
1. First, make sure if git is installed on host machine. Downloads can be found at above provided link.
2. Once Git is installed, find the install path (usually C:\Program Files\Git\bin, but can differ) and input it into **Manage Jenkins**>**Global Tool Configuration**>Git>Path to Git executable.

*To Be Continued...*