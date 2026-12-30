pipeline {
    agent any
    environment {
        PORT = '3000'
        PM2_HOME = '/home/ubuntu/.pm2'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Install Dependencies') {
            steps {
                sh '''
                    set -e
                    APP_DIR="/home/ubuntu/apps/express-app"
                    mkdir -p "$APP_DIR"
                    rsync -a --delete --exclude='.git' --exclude='node_modules' ./ "$APP_DIR/"
                    cd "$APP_DIR" && npm ci --omit=dev 
                '''
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    set -e
                    APP_DIR="/home/ubuntu/apps/express-app"
                    pm2 delete express-app 
                    pm2 start index.js --name express-app --cwd "$APP_DIR"
                    pm2 save
                '''
            }
        }
    }
}
