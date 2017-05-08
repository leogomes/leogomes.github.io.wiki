http://www.asktomash.com/create-jenkins-docker-container-and-run-first-maven-job-in-less-than-10-minutes/

Install docker and kitematic
```

$ docker pull jenkins

# Maps Jenkins port 8080 to 49001
# Maps container's /var/jenkins_home to ./jenkins
$ docker run -d -p 49001:8080 -v $PWD/jenkins:/var/jenkins_home:z -t jenkins

```
Wait for Jenkins to start
Follow instructions to unlock Jenkins
Build JMH Jenkins plugin: https://github.com/blackboard/jmh-jenkins
```
$ mvn clean install -DskipTests
```
Install the plugin that will be generated under ``target/jmhbenchmark.hpi``
Go to "Manage Jenkins" -> Plugin Manager -> Advanced -> Upload the .hpi file
