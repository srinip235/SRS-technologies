pipeline {
    agent any
    
    stages {
        stage('cloning repo'){
            steps {
                checkout scm
            }
        }
        stage('build stage'){
            steps {
                sh 'mvn install'
            }
        }
        stage('deployement stage'){
            steps {
                sh 'scp target/srs-technologies.war root@192.168.56.105:/root/tomcat/apache-tomcat-10.1.62/webapps'
            }
        }
        stage('tomcat start'){
            steps {
                sh 'ssh root@192.168.56.105 "/root/tomcat/apache-tomcat-10.1.62/bin/startup.sh"'
            }
        }
    }
}
