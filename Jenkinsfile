pipeline {
    agent any

    tools {
        maven 'M2_HOME'
        jdk 'JAVA_HOME'
    }

    environment {
        DOCKER_HUB_REPO = "firasferchichi/backend-app"
        IMAGE_TAG = "latest"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Récupération du code depuis Git réussie.'
            }
        }
        
        stage('Build & Test Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t backend-app:latest .'
                    sh "docker tag backend-app:latest ${DOCKER_HUB_REPO}:${IMAGE_TAG}"
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh "docker push ${DOCKER_HUB_REPO}:${IMAGE_TAG}"
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh 'docker rm -f mysql || true'
                sh 'docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=devops_db mysql:8.0'
            }
        }

        stage('Déploiement Backend') {
            steps {
                sh 'docker rm -f backend-app || true'
                sh "docker pull ${DOCKER_HUB_REPO}:${IMAGE_TAG}"
                sh "docker run -d --name backend-app -p 8080:8080 ${DOCKER_HUB_REPO}:${IMAGE_TAG}"
            }
        }

        stage('Vérification') {
            steps {
                echo '--- Liste des conteneurs ---'
                sh 'docker ps'
                echo '--- Logs du backend ---'
                sh 'sleep 5' 
                sh 'docker logs backend-app'
            }
        }
    }
}
