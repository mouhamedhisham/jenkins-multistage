pipeline {
    agent any

    environment {
        APP_NAME  = 'app-hello-nti'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Set Environment') {
            steps {
                script {
                    // GIT_BRANCH is set by Jenkins after checkout (may look like origin/dev)
                    def branch = env.GIT_BRANCH.replaceFirst('^origin/', '')

                    if (branch == 'dev') {
                        env.HOST_PORT = '5001'
                    } else if (branch == 'staging') {
                        env.HOST_PORT = '5002'
                    } else if (branch == 'prod') {
                        env.HOST_PORT = '5003
                        '
                    } else {
                        error "Branch '${branch}' is not supported (use dev / staging / prod)"
                    }

                    env.DEPLOY_ENV = branch
                    env.IMAGE_REPO = "${APP_NAME}-${branch}"   // separate Docker Hub repo per branch
                    env.CONTAINER  = "${APP_NAME}-${branch}"

                    echo "Branch=${branch} | Repo=${env.IMAGE_REPO} | Port=${env.HOST_PORT}"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_REPO}:${IMAGE_TAG} .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker',
                                                  usernameVariable: 'DOCKER_USERNAME',
                                                  passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin

                        docker tag ${IMAGE_REPO}:${IMAGE_TAG} $DOCKER_USERNAME/${IMAGE_REPO}:${IMAGE_TAG}
                        docker tag ${IMAGE_REPO}:${IMAGE_TAG} $DOCKER_USERNAME/${IMAGE_REPO}:latest

                        docker push $DOCKER_USERNAME/${IMAGE_REPO}:${IMAGE_TAG}
                        docker push $DOCKER_USERNAME/${IMAGE_REPO}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Approval (prod only)') {
            when { expression { env.DEPLOY_ENV == 'prod' } }
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input message: 'Deploy to PRODUCTION?', ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker',
                                                  usernameVariable: 'DOCKER_USERNAME',
                                                  passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        docker rm -f ${CONTAINER} || true
                        docker run -d --name ${CONTAINER} -p ${HOST_PORT}:5000 \
                            $DOCKER_USERNAME/${IMAGE_REPO}:${IMAGE_TAG}
                        docker ps --filter name=${CONTAINER}
                    '''
                }
            }
        }
    }
}
