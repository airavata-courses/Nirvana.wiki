# Run the following installation commands in your Jenkins instance:

1. sudo apt update

2. sudo apt install openjdk-8-jdk

3. wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -

4. sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

5. sudo apt install jenkins

### To check the status of Jenkins:

systemctl status jenkins

To access our Jenkins builds:

1. Follow the URL http://149.165.156.14:8080/ to view all the builds for our project. You can use username/password as jdeshkar/qwerty to login.

### To trigger the builds:

1. Clone the github repository.

2. Switch to Alpha_Testing branch.

3. Make a dummy commit and push it to the repository. You can see the builds being triggered in the Jenkins 
   dashboard.



