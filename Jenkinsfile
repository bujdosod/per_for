pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building..'
            }
        }
        stage('Test') {
            parellel {
                stage ('Test1') {
                    steps {
                    sh 'ls -la'
                    }
                }
                stage ('Test2') {
                    steps {
                    echo 'Testing2
                    {
                }         
        }
        stage('Deploy') {
            steps {
                echo 'Deploying....'
            }
        }
    }
}
