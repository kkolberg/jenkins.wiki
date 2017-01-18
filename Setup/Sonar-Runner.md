## Setup Sonar-runner

1. Run the following on the ec2 instance:

  ```sh
  wget http://repo1.maven.org/maven2/org/codehaus/sonar/runner/sonar-runner-dist/2.4/sonar-runner-dist-2.4.zip
  unzip sonar-runner-dist-2.4.zip
  rm -rf sonar-runner-dist-2.4.zip
  sudo mv sonar-runner-2.4 /usr/local/
  sudo ln -s /usr/local/sonar-runner-2.4/bin/sonar-runner /usr/bin/sonar-runner
  sudo vi /usr/local/sonar-runner-2.4/conf/sonar-runner.properties
  ```

2. Set the following:

  ```
  sonar.host.url=http://127.0.0.1/sonar:9000
  sonar.jdbc.url=<value>
  
  sonar.forceAuthentication=true
  sonar.login=<value>
  sonar.password=<value>
  ```