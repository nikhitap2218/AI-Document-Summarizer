stage('Deploy to Ubuntu EC2') {
    steps {
        sshagent(credentials: ['ubuntu_ec2_key']) {
            sh """
                ssh -o StrictHostKeyChecking=no ubuntu@${EC2_HOST} "docker pull ${IMAGE_NAME}:latest && (docker rm -f ai-summarizer 2>/dev/null || true) && docker run -d --restart unless-stopped --name ai-summarizer -p 80:5000 ${IMAGE_NAME}:latest"
            """
        }
    }
}