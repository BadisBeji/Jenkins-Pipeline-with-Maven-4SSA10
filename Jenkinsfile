pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    environment {
        REGISTRY = 'localhost:5001'     // registre Docker privé (avec authentification)
        NETWORK  = 'backend-net'        // réseau commun backend-app <-> mysql
    }

    stages {
        stage('Git') {
            steps {
                git branch: 'atelier3-cd',
                    url: 'https://github.com/BadisBeji/Jenkins-Pipeline-with-Maven-4SSA10.git'
            }
        }

        stage('Build & Test Maven') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t backend-app:latest .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'registry-creds',
                        usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login "$REGISTRY" -u "$REG_USER" --password-stdin
                        docker tag backend-app:latest $REGISTRY/backend-app:latest
                        docker push $REGISTRY/backend-app:latest
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network inspect $NETWORK >/dev/null 2>&1 || docker network create $NETWORK
                    docker start mysql 2>/dev/null || docker run -d --name mysql --network $NETWORK \
                        -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test_db \
                        -v mysql-cd-data:/var/lib/mysql mysql:8.0
                    timeout 120 sh -c 'until docker exec mysql mysqladmin ping -h 127.0.0.1 -proot --silent; do sleep 3; done'
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app 2>/dev/null || true
                    docker rm backend-app 2>/dev/null || true
                    docker pull $REGISTRY/backend-app:latest
                    docker run -d --name backend-app --network $NETWORK -p 8088:8080 \
                        -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true" \
                        $REGISTRY/backend-app:latest
                '''
            }
        }

        stage('Vérification avec logs') {
            steps {
                sh '''
                    timeout 120 sh -c 'until docker logs backend-app 2>&1 | grep -q "Started BackendApplication"; do sleep 3; done'
                    docker ps
                    docker logs --tail 30 backend-app
                    curl -sf http://localhost:8088/projet/all && echo "  <- API OK"
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout $REGISTRY || true'
        }
        success {
            echo 'Pipeline CD réussi : backend-app déployé'
        }
        failure {
            echo 'Échec du pipeline'
            sh 'docker logs --tail 50 backend-app || true'
        }
    }
}
