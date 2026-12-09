pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/70172099-dev/jenkins.git'
            }
        }
        stage('SonarQube Scan') {
            steps {
                withSonarQubeEnv('Sonar-Server') {
                    sh "${tool 'sonar-scanner'}/bin/sonar-scanner -Dsonar.projectKey=my-website -Dsonar.projectName=My-Website -Dsonar.sources=."
                }
            }
        }
        stage('Deploy to Docker') {
            steps {
                sshPublisher(publishers: [sshPublisherDesc(
                    configName: 'docker-server',
                    transfers: [sshTransfer(
                        sourceFiles: '**/*',
                        remoteDirectory: 'website',
                        execCommand: '''
                            cd /home/ubuntu/website
                            docker stop my-web-container || true
                            docker rm my-web-container || true
                            docker build -t my-website-image .
                            docker run -d --name my-web-container --restart unless-stopped -p 80:80 my-website-image
                        '''
                    )]
                )])
            }
        }
    }
}
