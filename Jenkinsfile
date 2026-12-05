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
 stage('Build') {
    agent {
        label 'node1'
    }

    tools {
        maven 'maven123'
    }

    steps {
        echo 'Starting Maven Build'

        sh 'mvn clean package'

        echo 'Maven Build Completed'

        stash name: 'application',
              includes: 'target/*.war'
    }
}
