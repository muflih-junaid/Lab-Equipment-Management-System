
pipeline {
    agent {
        label 'rootless-user-agent'
    }

    environment {
        DOCKER_HOST = "unix:///run/user/1001/docker.sock"
        PATH = "/home/user/.nvm/versions/node/v26.13.1/bin:${env.PATH}"
        FRONTEND_IMAGE = "muflihjunaid/lab-equipment-frontend"
        BACKEND_IMAGE = "muflihjunaid/lab-equipment-backend"
    }

    options {
        timestamps()
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {

        // ==========================================
        // 1. CHECKOUT
        // ==========================================

        stage('Checkout') {
            steps {
                checkout scm
            }
        }
// ==========================================
// 2. GENERATE IMAGE VERSION
// ==========================================

stage('Generate Image Tag') {
    steps {
        script {
            env.IMAGE_TAG = sh(
                script: 'git rev-parse --short=12 HEAD',
                returnStdout: true
            ).trim()

            echo "Docker image version: ${env.IMAGE_TAG}"
        }
    }
}

        // ==========================================
        // 2. INJECT JENKINS SECRET FILES
        // ==========================================

        stage('Prepare Environment') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'project-env',
                        variable: 'PROJECT_ENV_FILE'
                    ),
                    file(
                        credentialsId: 'frontend-env',
                        variable: 'FRONTEND_ENV_FILE'
                    ),
                    file(
                        credentialsId: 'backend-env',
                        variable: 'BACKEND_ENV_FILE'
                    )
                ]) {
                    sh '''
                        set +x
                        umask 077

                        install -m 600 "$PROJECT_ENV_FILE" .env
                        install -m 600 "$FRONTEND_ENV_FILE" frontend/.env
                        install -m 600 "$BACKEND_ENV_FILE" backend/.env

                        echo "Environment files prepared successfully."
                    '''
                }
            }
        }

        // ==========================================
        // 3. FRONTEND CI
        // ==========================================

        stage('Frontend CI') {
            steps {
                dir('frontend') {
                    sh '''
                        npm ci

                        echo "Running frontend lint..."
                        npm run lint

                        echo "Building frontend..."
                        VITE_API_URL=/api npm run build
                    '''
                }
            }
        }

        // ==========================================
        // 4. BACKEND CI
        // ==========================================

        stage('Backend CI') {
            steps {
                dir('backend') {
                    sh '''
                        npm ci

                        echo "Running backend lint..."
                        npm run lint

                        echo "Running backend tests..."
                        npm test
                    '''
                }
            }
        }

        // ==========================================
        // 5. DATABASE VALIDATION
        // ==========================================

        stage('Database Validation') {
            steps {
                sh '''
                    echo "Checking database files..."

                    test -f database/schema.sql
                    test -f database/seed.sql

                    echo "Validating Docker Compose configuration..."

                    docker compose config -q

                    echo "Database configuration validation passed."
                '''
            }
        }

        // ==========================================
// BUILD DOCKER IMAGES
// ==========================================

stage('Build Docker Images') {
    parallel {

        stage('Frontend Image') {
            steps {
                sh '''
                    docker build --pull \
                        -t "$FRONTEND_IMAGE:$IMAGE_TAG" \
                        ./frontend
                '''
            }
        }

        stage('Backend Image') {
            steps {
                sh '''
                    docker build --pull \
                        -t "$BACKEND_IMAGE:$IMAGE_TAG" \
                        ./backend
                '''
            }
        }
    }
}

// ==========================================
// PUSH IMAGES TO DOCKER HUB
// ==========================================

stage('Push Images to Docker Hub') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'dockerhub-credentials',
                usernameVariable: 'DOCKERHUB_USER',
                passwordVariable: 'DOCKERHUB_TOKEN'
            )
        ]) {
            sh '''
                set +x

                export DOCKER_CONFIG="$WORKSPACE/.docker"
                mkdir -p "$DOCKER_CONFIG"

                trap '
                    docker logout >/dev/null 2>&1 || true
                    rm -rf "$DOCKER_CONFIG"
                ' EXIT

                echo "Authenticating with Docker Hub..."

                printf '%s' "$DOCKERHUB_TOKEN" | \
                    docker login \
                    --username "$DOCKERHUB_USER" \
                    --password-stdin

                echo "Pushing frontend image..."

                docker push "$FRONTEND_IMAGE:$IMAGE_TAG"

                echo "Pushing backend image..."

                docker push "$BACKEND_IMAGE:$IMAGE_TAG"

                echo "Docker Hub publishing completed."
            '''
        }
    }
}

// ==========================================
// FINAL VALIDATION
// ==========================================

stage('Final Validation') {
    steps {
        sh '''
            echo "Checking generated Docker images..."

            docker image inspect "$FRONTEND_IMAGE:$IMAGE_TAG"
            docker image inspect "$BACKEND_IMAGE:$IMAGE_TAG"

            echo "Verifying published image tags locally..."

            echo "Frontend: $FRONTEND_IMAGE:$IMAGE_TAG"
            echo "Backend: $BACKEND_IMAGE:$IMAGE_TAG"

            echo "All CI validations passed."
        '''
    }
}

    } // End of stages

    // ==========================================
    // POST BUILD
    // ==========================================

    post {
        success {
            echo 'CI SUCCESS: All checks passed!'
            echo "Published image version: ${env.IMAGE_TAG}"
        }

        failure {
            echo 'CI FAILED: Check Jenkins Console Output.'
        }

        always {
            sh '''
                rm -f .env
                rm -f frontend/.env
                rm -f backend/.env
            '''

            echo 'Temporary environment files cleaned.'
            echo 'CI pipeline completed.'
        }
    }
}
