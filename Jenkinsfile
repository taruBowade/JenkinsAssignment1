pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/taruBowade/JenkinsAssignment1.git'
            }
        }

        stage('Copy to Folder') {
            steps {
                sh '''
                    mkdir -p /home/ubuntu/TaruJenikns-1
                    cp -r * /home/ubuntu/TaruJenikns-1/
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'ls -l /home/ubuntu/TaruJenikns-1'
            }
        }
    }
}
