pipeline {
    agent any
    tools {
        nodejs 'my-nodejs'
    }
    stages {
        stage('Increment version') {
            when {
                expression {
                    return env.GIT_BRANCH in ['main', 'origin/main']
                }
            }
            steps {
                script {
                    dir("app") {
                        echo "incrementing app version..."
                        sh "npm version minor --no-git-tag-version"
                        
                        def packageJson = readJSON file: 'package.json'
                        def version = packageJson.version

                        env.IMAGE_NAME = "$version-$BUILD_NUMBER"
                    }
                }
            }
        }

        stage('Run tests') {
            steps {
                script {
                    dir("app") {
                        echo "Running tests..."
                        sh "npm install"
                        sh "npm run test"
                    }
                }
            }
        }

        stage('Build and Push docker image') {
            when {
                expression {
                    return env.GIT_BRANCH in ['main', 'origin/main']
                }
            }
            steps {
                script {
                    echo 'building the docker image...'
                    withCredentials([usernamePassword(credentialsId: 'docker-hub-repo', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                        sh "docker build -t cvacal96/demo-app:${IMAGE_NAME} ."
                        sh 'echo $PASS | docker login -u $USER --password-stdin'
                        sh "docker push cvacal96/demo-app:${IMAGE_NAME}"
                    }
                }
            }
        }
        
        stage('deploy to EC2') {
            when {
                expression {
                    return env.GIT_BRANCH in ['main', 'origin/main']
                }
            }
            steps {
                script {
                    def shellCmd = "bash ./server-cmds.sh ${IMAGE_NAME}"
                    def ec2Instance = "ec2-user@32.200.255.57"
        
                    sshagent(['ec2-server-key']) {
        
                        // DEBUG: Show SSH key fingerprint
                        echo "Validating SSH key..."
                        sh 'ssh-add -E sha256 -l'
        
                        // DEBUG: Test SSH authentication
                        echo "Testing SSH connection..."
                        sh "ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=no ${ec2Instance} 'whoami && hostname'"
        
                        // Copy deployment files
                        echo "Copying deployment files..."
        
                        sh "scp -o StrictHostKeyChecking=no server-cmds.sh ${ec2Instance}:/home/ec2-user"
        
                        sh "scp -o StrictHostKeyChecking=no docker-compose.yaml ${ec2Instance}:/home/ec2-user"
        
                        // Deploy application
                        echo "Deploying application..."
        
                        sh "ssh -o StrictHostKeyChecking=no ${ec2Instance} ${shellCmd}"
                    }
                }
            }
        }

        stage('commit version update') {
            when {
                expression {
                    return env.GIT_BRANCH in ['main', 'origin/main']
                }
            }
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'github-credentials', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                        
                        sh 'git config --global user.email "jenkins@example.com"'
                        sh 'git config --global user.name "jenkins"'
                        sh 'git remote set-url origin https://$USER:$PASS@github.com/cvacal96/jenkins-exercise.git'
                        sh 'git add .'
                        sh 'git commit -m "ci: version bump"'
                        sh 'git push origin HEAD:main'
                    }
                }
            }
        }
    }
}
