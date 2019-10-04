## **Links:**
* https://www.blazemeter.com/blog/how-to-integrate-your-github-repository-to-your-jenkins-project/

### **Getting Git Ready**

1. As a contributor within the UniversityOfSaskatchewanCMPT371/term-project-fall2019-team-1 repo, select the *'Settings'* menu on the far right of the top bar.

2. Within the *'Settings'* page *'Options'* left side bar, select the *'Webhooks'* option.

3. With the *'Webhooks'* option, Select *'Add Webhook'*. Add the following and press save:
    * **Payload URL > http://cmpt371g1.usask.ca:8080/github-webhook/** \n
    * **Content type > application/json**
    * **Secret > (leave blank)**
    * **Which events would you like to trigger this webhook? > Let me select individual events. > ✅ Pull requests, ✅ Pushes** (Note: Individual events may vary based on the type of automated build you are trying to make)
    * **✅ Active**

4. Now, on the Jenkins server (http://cmpt371g1.usask.ca:8080), login as a valid Jenkins user and select *'New Item'* on the side menu.

5. Enter a meaningful build name and select *'freestyle project'*. Within the new build automation setup menu, select the following:
    * **Source Code Management > Git > Repository URL > https://github.com/UniversityOfSaskatchewanCMPT371/term-project-fall2019-team-1.git**
    * **Build Triggers > ✅ GitHub hook trigger for GITScm polling**

At this point whatever other build steps will trigger once the code-base has been pulled or pushed (or whatever settings where set in step 3)