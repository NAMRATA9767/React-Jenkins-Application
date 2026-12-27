pipeline {
    agent any

    stages {
        stage('Install Tools') {
            steps {
                sh 'sudo apt update'
                sh 'sudo apt install -y nodejs npm nginx'
            }
        }
        stage('Install Dependencies') {
            steps {
                dir('react-jenkins-application') {
                    sh 'npm install'
                }
            }
        }
        stage('Build') {
            steps {
                dir('react-jenkins-application') {
                    sh 'npm run build'
                }
            }
        }
        stage('Deploy') {
            steps {
                dir('React-Jenkins-Application') {
                    sh 'sudo cp -r dist/* /var/www/html/'
                }
                sh 'sudo systemctl restart nginx'
            }
        }
    }
}