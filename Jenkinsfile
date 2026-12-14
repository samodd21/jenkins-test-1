pipeline {
    agent {
        label 'jenkins-agent'
    }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    environment {
        DEPLOY_USER = 'deploy'
        DEPLOY_HOST = '192.168.X.X'
        DEPLOY_PATH = '/var/www/jenkins-site'
    }

    stages {

        stage('Checkout') {
            steps {
                echo '===== CHECKOUT STAGE ====='
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo '===== BUILD STAGE ====='

                sh '''
                    mkdir -p build
                    cp index.html build/index.html
                '''
            }
        }

        stage('Test') {
            steps {
                echo '===== TEST STAGE ====='

                sh '''
                    test -s build/index.html
                    grep -q "<h1>" build/index.html
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo '===== DEPLOY STAGE ====='

                sh '''
                    scp -B -i ~/.ssh/deploy_key \
                    build/index.html \
                    ${DEPLOY_USER}@${DEPLOY_HOST}:${DEPLOY_PATH}/
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful'
        }

        failure {
            echo 'Pipeline Failed'
        }
    }
}
