pipeline {
    agent any
    
    environment {
        SERVER_IP = "13.203.210.238" 
        SSH_CRED_ID = "deploy-ssh-key" 
        APP_DIR = "/var/www/my-app"
    }

    stages {
        stage("Install Dependencies") {
            steps {
                sh "npm install"
            }
        }

        stage("Run Tests") {
            steps {
                sh "npm test"
            }
        }

        stage("Deploy to Server") {
            steps {
                sshagent([env.SSH_CRED_ID]) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ubuntu@${env.SERVER_IP} << "EOF"
                            sudo mkdir -p ${env.APP_DIR}
                            sudo chown -R ubuntu:ubuntu ${env.APP_DIR}
                            cd ${env.APP_DIR}
                            
                            if [ -d .git ]; then
                                git pull origin main
                            else
                                echo "Please clone the repo manually on the server first in ${env.APP_DIR}"
                            fi
                            
                            npm install --production
                            pm2 restart my-app || pm2 start index.js --name "my-app"
EOF
                    """
                }
            }
        }
    }
}
