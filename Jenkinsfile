//Load groovy 
def gv

pipeline {
    agent any

    stages {
        stage("init") {
            steps {
                script {
                    gv = load "script.groovy"
                }
            }
        }
        stage("Build") {
            steps {
                script {
                    gv.buildApp ()         
                }
            }
        }
        
        stage('Test') {
            parallel {
                stage ('Test1') {
                    steps {
                        script {
                            gv.testApp1()
                        }
                    }
                }
                stage ('Test2') {
                    steps {
                        script {
                            gv.testApp2()
                        }          
                    }
                }
            }
        }    
        stage('Deploy') {
            steps {
                script {
                    gv.deployApp ()
                }
            }
        }
    } 
}
