```

$ docker pull jenkins

# Maps Jenkins port 8080 to 49001
# Maps container's /var/jenkins_home to ./jenkins
$ docker run -d -p 49001:8080 -v $PWD/jenkins:/var/jenkins_home:z -t jenkins

```