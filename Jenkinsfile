pipeline {

    agent none

    stages {

        stage('Checkout') {
            agent {
                label 'node1'
            }

            steps {
                checkout scm

                echo 'Source code downloaded from GitHub'
            }
        }

        stage('Build') {
            agent {
                label 'node1'
            }

            tools {
                maven 'maven123'
            }

            steps {
                echo 'Building Java Maven application'

                sh 'mvn clean package'

                echo 'Build completed successfully'

                stash name: 'application',
                      includes: 'target/*.war'
            }
        }

        stage('Deploy') {
            agent {
                label 'node2'
            }

            steps {
                echo 'Deploying application to Tomcat'

                unstash 'application'

                sh '''
                    sudo install -m 0644 target/myapp-1.0.war \
                    /var/lib/tomcat10/webapps/myapp.war
                '''

                echo 'Application deployed successfully'
            }
        }
    }
}
