## Setup of Ec2

1. Create ec2 instance on aws with enough storage space
2. Download key (used for ssh into service)
3. Make sure the ec2's inbound rules allow your machine or 0.0.0.0/0 (all)
4. ssh into ec2 instance using key
5. setup tools (git, nvm, node, sonar)

  ```sh
  sudo yum update -y
  sudo yum remove -y java
  sudo yum install -y java-1.8.0-openjdk
  sudo yum install -y git
  sudo -i
  curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.1/install.sh | bash
  source ~/.bashrc
  nvm install stable
  nvm alias default stable
  sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-ports 8080
  ```