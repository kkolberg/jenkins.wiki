## Setup sonar
1. Run the following commands on the ec2 terminal:

  ```sh
  wget https://sonarsource.bintray.com/Distribution/sonarqube/sonarqube-5.6.4.zip
  unzip sonarqube-5.6.4.zip
  rm -rf sonarqube-5.6.4.zip
  sudo mv sonarqube-5.6.4 /usr/local/
  sudo ln -s /usr/local/sonarqube-5.6.4/ /usr/local/sonar
  sudo ln -s /usr/local/sonar/bin/linux-x86-64/sonar.sh /usr/bin/sonar
  ```

2. Create mysql instance in aws. Make sure it is on the same vpc as ec2.
3. Create a blank schema and user with permission to that schema
4. On ec2 instance run the following command in terminal:

  ```sh
  sudo vi /usr/local/sonar/conf/sonar.properties
  ```

  Set:

  ```
  sonar.web.host=127.0.0.1
  sonar.web.context=/sonar
  sonar.jdbc.username=<value>
  sonar.jdbc.password=<value>
  sonar.jdbc.url=<value>
  ```

6. Uncomment and set sonar.jdbc.username, sonar.jdbc.password, and sonar.jdbc.url
7. Save file
8. Run the following to start sonar

  ```sh
  sudo sh /usr/local/sonar/bin/linux-x86-64/sonar.sh start
  sudo sh /usr/local/sonar/bin/linux-x86-64/sonar.sh status
  ```

  Should say running.
  
9. Add SONAR_HOME

  ```sh
  sudo touch /etc/profile.d/sonar.sh
  sudo vi /etc/profile.d/sonar.sh
  ```

  Add the following, also add $SONAR_HOME to the path:

  ```
  SONAR_HOME=/usr/local/sonar
  export SONAR_HOME
  ```

10. To setup as a service:

  ```sh
  sudo touch /etc/init.d/sonar
  sudo vi /etc/init.d/sonar
  ```

  Add the following text to that sonar file:

  ```
  #!/bin/sh
  #
  # rc file for SonarQube
  #
  # chkconfig: 345 96 10
  # description: SonarQube system (www.sonarsource.org)
  #
  ### BEGIN INIT INFO
  # Provides: sonar
  # Required-Start: $network
  # Required-Stop: $network
  # Default-Start: 3 4 5
  # Default-Stop: 0 1 2 6
  # Short-Description: SonarQube system (www.sonarsource.org)
  # Description: SonarQube system (www.sonarsource.org)
  ### END INIT INFO

  /usr/bin/sonar $*
  ```

  Then run:

  ```sh
  sudo chmod 755 /etc/init.d/sonar
  sudo chkconfig --add sonar
  ```
  
11. In your browser go to ec2's address and port 9000.
12. Default user and password is admin
13. Setup admin account with real password
14. Go to Administration->Security
15. Remove the "Anyone" group from everything, replace with sonar-user
16. Create user for sonar-runner to use