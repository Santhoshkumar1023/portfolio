pipeline {

    agent any

    environment {
        NETLIFY_AUTH_TOKEN = credentials('netlify-auth-token')
        NETLIFY_SITE_ID    = credentials('netlify-site-id')
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 15, unit: 'MINUTES')
        disableConcurrentBuilds()
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                }
                echo "Branch: ${env.BRANCH_NAME} | Commit: ${env.GIT_COMMIT_SHORT}"
            }
        }

        stage('Validate HTML') {
            steps {
                sh '''
                    if ! command -v html-validate > /dev/null 2>&1; then
                        npm install -g html-validate --silent
                    fi
                    html-validate index.html || echo "WARNING: HTML issues found (non-blocking)"
                '''
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    if git ls-files | grep -E "^\\.env(\\..*)?\$"; then
                        echo "ERROR: .env file is tracked by Git!"
                        exit 1
                    fi
                    echo "No .env secrets found. OK."
                    for HEADER in "X-Frame-Options" "X-Content-Type-Options" "X-XSS-Protection"; do
                        grep -q "$HEADER" netlify.toml && echo "$HEADER: present" || echo "$HEADER: MISSING"
                    done
                '''
            }
        }

        stage('Deploy') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        sh """
                            netlify deploy --dir='.' --prod \
                                --auth \$NETLIFY_AUTH_TOKEN \
                                --site \$NETLIFY_SITE_ID
                        """
                    } else {
                        sh """
                            netlify deploy --dir='.' \
                                --auth \$NETLIFY_AUTH_TOKEN \
                                --site \$NETLIFY_SITE_ID
                        """
                    }
                }
            }
        }

    }

    post {
        success {
            echo "Pipeline SUCCEEDED | Branch: ${env.BRANCH_NAME} | Commit: ${env.GIT_COMMIT_SHORT}"
        }
        failure {
            echo "Pipeline FAILED | Branch: ${env.BRANCH_NAME} | Commit: ${env.GIT_COMMIT_SHORT}"
        }
        always {
            sh 'rm -f netlify-deploy-output.json'
        }
    }

}