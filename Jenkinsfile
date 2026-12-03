pipeline {
    agent any

    environment {
        IMAGE = 'fsl2023/gitops-demo'
        TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/fsl2023/demo-app-forArgoCD.git'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $IMAGE:$TAG .'
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'USER',
                        passwordVariable: 'TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$TOKEN" | docker login \
                          -u "$USER" --password-stdin
                        docker push $IMAGE:$TAG
                        docker logout
                    '''
                }
            }
        }

        stage('Update GitOps Repo') {
            steps {
                withCredentials([
                    gitUsernamePassword(
                        credentialsId: 'github-creds'
                    )
                ]) {
                    sh '''
                        mkdir -p gitops
                        cd gitops

                        git clone https://github.com/fsl2023/demo-app-forArgoCD.git .

                        sed -i "s|image: .*|image: $IMAGE:$TAG|" \
                          nginx/deployment.yaml

                        git config user.name "Jenkins"
                        git config user.email "jenkins@example.com"

                        git add nginx/deployment.yaml
                        git commit -m "Deploy build $TAG"
                        git push origin main
                    '''
                }
            }
        }
    }

    post {
        always {
            deleteDir()
        }
    }
}
