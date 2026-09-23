// ============================================================
//  Jenkinsfile - Santhoshkumar M Portfolio CI/CD Pipeline
//  Tech Stack : Static HTML / CSS / JS -> Netlify
//  Trigger    : Push / PR to main branch
// ============================================================

pipeline {

    // ── Agent ─────────────────────────────────────────────────
    agent any

    // ── Global Environment Variables ──────────────────────────
    environment {
        // Netlify credentials stored in Jenkins Credentials Store
        // Kind: Secret Text  |  ID: netlify-auth-token
        NETLIFY_AUTH_TOKEN = credentials('netlify-auth-token')
        // Kind: Secret Text  |  ID: netlify-site-id
        NETLIFY_SITE_ID    = credentials('netlify-site-id')

        // Deployment target label (set during Deploy stage)
        DEPLOY_LABEL = 'N/A'
    }

    // ── Build Triggers ────────────────────────────────────────
    triggers {
        // Poll SCM every 5 minutes if webhooks are not configured
        pollSCM('H/5 * * * *')
    }

    // ── Pipeline Options ──────────────────────────────────────
    options {
        // Keep only the last 10 builds to save disk space
        buildDiscarder(logRotator(numToKeepStr: '10'))
        // Abort the build if it runs longer than 15 minutes
        timeout(time: 15, unit: 'MINUTES')
        // Do not run concurrent builds on the same branch
        disableConcurrentBuilds()
        // Add timestamps to every log line
        timestamps()
    }

    // ════════════════════════════════════════════════════════
    //  S T A G E S
    // ════════════════════════════════════════════════════════
    stages {

        // ── 1. Checkout ──────────────────────────────────────
        stage('Checkout') {
            steps {
                echo '>> Stage 1: Checkout'
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                    env.GIT_COMMIT_MSG = sh(
                        script: 'git log -1 --pretty=%B',
                        returnStdout: true
                    ).trim()
                    echo "Branch  : ${env.BRANCH_NAME}"
                    echo "Commit  : ${env.GIT_COMMIT_SHORT}"
                    echo "Message : ${env.GIT_COMMIT_MSG}"
                }
            }
        }

        // ── 2. Validate HTML ─────────────────────────────────
        stage('Validate HTML') {
            steps {
                echo '>> Stage 2: HTML Validation'
                sh '''
                    if ! command -v html-validate > /dev/null 2>&1; then
                        echo "Installing html-validate..."
                        npm install -g html-validate --silent
                    fi
                    echo "Running HTML validation on index.html..."
                    html-validate index.html --formatter stylish \
                        || echo "WARNING: HTML validation warnings found (non-blocking)"
                '''
            }
        }

        // ── 3. Security / Secrets Scan ───────────────────────
        stage('Security Scan') {
            steps {
                echo '>> Stage 3: Security Scan'
                sh '''
                    echo "Scanning for accidental secrets..."

                    if git ls-files | grep -E "^\\.env(\\..*)?\$"; then
                        echo "ERROR: .env file is tracked by Git!"
                        exit 1
                    fi

                    if grep -rE "(AKIA[0-9A-Z]{16}|password\\s*=|secret\\s*=|api_key\\s*=)" \
                        --include="*.html" --include="*.js" --include="*.css" . 2>/dev/null; then
                        echo "WARNING: Potential secret pattern detected - please review."
                    else
                        echo "OK: No secrets found in source files."
                    fi

                    echo "Verifying security headers in netlify.toml..."
                    for HEADER in "X-Frame-Options" "X-Content-Type-Options" "X-XSS-Protection"; do
                        if grep -q "$HEADER" netlify.toml; then
                            echo "  OK: $HEADER present"
                        else
                            echo "  WARNING: $HEADER MISSING"
                        fi
                    done
                '''
            }
        }

        // ── 4. Code Quality ──────────────────────────────────
        stage('Code Quality') {
            steps {
                echo '>> Stage 4: Code Quality'
                sh '''
                    echo "Repository file summary:"
                    echo "  HTML files : $(find . -name '*.html' ! -path './.git/*' | wc -l)"
                    echo "  JS files   : $(find . -name '*.js'   ! -path './.git/*' | wc -l)"
                    echo "  CSS files  : $(find . -name '*.css'  ! -path './.git/*' | wc -l)"

                    echo ""
                    echo "File size check (warn if index.html > 200 KB):"
                    HTML_SIZE=$(wc -c < index.html)
                    echo "  index.html = ${HTML_SIZE} bytes"
                    if [ "$HTML_SIZE" -gt 204800 ]; then
                        echo "  WARNING: index.html exceeds 200 KB - consider splitting assets."
                    else
                        echo "  OK: File size is within acceptable limits."
                    fi
                '''
            }
        }

        // ── 5. Install Netlify CLI ───────────────────────────
        stage('Install Netlify CLI') {
            steps {
                echo '>> Stage 5: Install Netlify CLI'
                sh '''
                    if ! command -v netlify > /dev/null 2>&1; then
                        echo "Installing Netlify CLI globally..."
                        npm install -g netlify-cli --silent
                    fi
                    netlify --version
                '''
            }
        }

        // ── 6. Deploy ────────────────────────────────────────
        stage('Deploy') {
            steps {
                echo '>> Stage 6: Deploy to Netlify'
                script {
                    def deployMessage = "CI deploy | branch:${env.BRANCH_NAME} | commit:${env.GIT_COMMIT_SHORT} | ${env.GIT_COMMIT_MSG}"

                    if (env.BRANCH_NAME == 'main') {
                        echo "Deploying to PRODUCTION..."
                        sh """
                            netlify deploy \\
                                --dir='.' \\
                                --prod \\
                                --message '${deployMessage}' \\
                                --auth \$NETLIFY_AUTH_TOKEN \\
                                --site \$NETLIFY_SITE_ID
                        """
                        env.DEPLOY_LABEL = 'Production'
                    } else {
                        echo "Deploying PREVIEW for branch: ${env.BRANCH_NAME}..."
                        sh """
                            netlify deploy \\
                                --dir='.' \\
                                --message '${deployMessage}' \\
                                --auth \$NETLIFY_AUTH_TOKEN \\
                                --site \$NETLIFY_SITE_ID \\
                                --json > netlify-deploy-output.json 2>&1 || true

                            cat netlify-deploy-output.json

                            if command -v jq > /dev/null 2>&1; then
                                PREVIEW_URL=\$(jq -r '.deploy_url // "N/A"' netlify-deploy-output.json)
                                echo "Preview URL: \$PREVIEW_URL"
                            fi
                        """
                        env.DEPLOY_LABEL = 'Preview'
                    }
                }
            }
        }

        // ── 7. Smoke Test (main only) ─────────────────────────
        stage('Smoke Test') {
            when {
                branch 'main'
            }
            steps {
                echo '>> Stage 7: Smoke Test (Production)'
                script {
                    sleep(time: 10, unit: 'SECONDS')
                    // Replace with your actual Netlify custom domain if available
                    def siteUrl = "https://${env.NETLIFY_SITE_ID}.netlify.app"
                    sh """
                        echo "Checking site: ${siteUrl}"
                        HTTP_STATUS=\$(curl -o /dev/null -s -w "%{http_code}" --max-time 30 "${siteUrl}")
                        echo "HTTP Status: \$HTTP_STATUS"
                        if [ "\$HTTP_STATUS" -ne 200 ]; then
                            echo "FAILED: Smoke test failed - site returned HTTP \$HTTP_STATUS"
                            exit 1
                        fi
                        echo "PASSED: Site is live!"
                    """
                }
            }
            post {
                failure {
                    echo "Smoke test FAILED - the production site may be down!"
                }
            }
        }

    } // end stages

    // ════════════════════════════════════════════════════════
    //  P O S T   A C T I O N S
    // ════════════════════════════════════════════════════════
    post {

        success {
            echo "Pipeline SUCCEEDED | Branch: ${env.BRANCH_NAME} | Commit: ${env.GIT_COMMIT_SHORT} | Target: ${env.DEPLOY_LABEL}"
        }

        failure {
            echo "Pipeline FAILED | Branch: ${env.BRANCH_NAME} | Commit: ${env.GIT_COMMIT_SHORT} | Check the logs above."
        }

        unstable {
            echo "Pipeline UNSTABLE - review the log for warnings."
        }

        always {
            sh 'rm -f netlify-deploy-output.json'
            echo "Workspace cleaned."
        }

    } // end post

} // end pipeline