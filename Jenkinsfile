pipeline {
    agent{
         docker{
             image 'python:3.9'
         }
    }
    stages {
        stage('Run App') {
            steps {
                sh 'python app.py'
            }
        }
    }
}
