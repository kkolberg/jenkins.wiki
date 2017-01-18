## Install jenkins

1. Run the below commands in terminal:

  ```sh
  sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
  sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
  sudo yum install -y jenkins
  sudo usermod -a -G nvmusers jenkins
  sudo vi /etc/sysconfig/jenkins
  ```

  Add: 

  ```
  source /etc/profile
  ```

  Set:

  ```
  JENKINS_ARGS="--prefix=/jenkins"
  ```

  Then:
  
  ```sh
  sudo service jenkins start
  sudo chkconfig jenkins on
  ```

2. In your browser, navigate to the ec2 address with port 80
3. It will want a generated password from the log file (may require sudo).
  
  ```sh
  more /var/log/jenkins/jenkins.log
  ```
   
   Keep scrolling until you see something like:
   
  ```sh
  *************************************************************
  *************************************************************
  *************************************************************

  Jenkins initial setup is required. An admin user has been created and a password generated.
  Please use the following password to proceed to installation:

  <your password>

  This may also be found at: /var/lib/jenkins/secrets/initialAdminPassword

  *************************************************************
  *************************************************************
  *************************************************************
  ```
    
4. Log in
5. Change Admin password and username
6. Install standard plugins
7. Install the following plugings:

  * Dynamic Parameter Plug-in
  * Environment Injector Plugin
  * Readonly Parameter Plugin

8. Configure Dynamic Parameter Plug-in

  * Open the Scriptler page in jenkins
  * Add new Script
  * Set Id and Name to TagBranhes
  * Paste groovy code from getTagsBranches.groovy
  * Submit
  * Reopen Script to edit
  * Enable Define script parameters
  * Name it Repo
  * submit

9. Add Git Credentials

  * Create [Git ssh key](https://help.github.com/articles/generating-an-ssh-key/) - Dont use a passphrase
  * Open Credentials page in jenkins
  * Open global
  * Add Credentials
  * Select SSH Username with private key
  * Set Username and Id to jenkins-git
  * Select Enter directly for private key
  * Paste in private created for Git

10. Add AWS Credentials

  * Generate aws access keys
  * Open Credentials page in jenkins
  * Open global
  * Add Credentials
  * Select Secret text
  * Set Secret to aws_access_key_id from aws
  * Set ID to AWS_ACCESS_KEY_ID
  * Repeat for aws_secret_access_key, but name it AWS_SECRET_ACCESS_KEY

11. Enable any groovy signatures that the jobs might need
12. Configure url so Jenkins knows how to refer to itself

  * Under Manage Jenkins > Configure System look for section Jenkins Location
  * Set Global Jenkins URL to https://<base url>/jenkins/