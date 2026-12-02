
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checkout successful'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Student Portal'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f index.html'
                echo 'Student Portal test successful'
            }
        }

    }
}
