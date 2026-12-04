pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        LOCAL_IMAGE = 'backend-app:latest'
        REGISTRY_IMAGE = 'linaa12m/backend-app:latest'
        NETWORK_NAME = 'cd-network'
        MYSQL_DATABASE = 'test_db'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test Maven') {
            steps {
                sh 'mvn clean verify'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t "$LOCAL_IMAGE" .
                    docker tag "$LOCAL_IMAGE" "$REGISTRY_IMAGE"
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin

                        docker push "$REGISTRY_IMAGE"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy MySQL') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'mysql-credentials',
                        usernameVariable: 'MYSQL_USER',
                        passwordVariable: 'MYSQL_PASSWORD'
                    ),
                    string(
                        credentialsId: 'mysql-root-password',
                        variable: 'MYSQL_ROOT_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        docker network inspect "$NETWORK_NAME" >/dev/null 2>&1 || docker network create "$NETWORK_NAME"

                        docker volume create cd-mysql-data

                        if docker container inspect mysql >/dev/null 2>&1; then

                            if [ "$(docker inspect -f '{{index .Config.Labels "project"}}' mysql)" != "spring-boot-devops" ]; then
                                echo "Conflit : le conteneur mysql appartient a un autre projet."
                                exit 1
                            fi

                            docker start mysql

                        else

                            docker run -d --name mysql --label project=spring-boot-devops --network "$NETWORK_NAME" --restart unless-stopped -e MYSQL_ROOT_PASSWORD -e MYSQL_DATABASE -e MYSQL_USER -e MYSQL_PASSWORD -v cd-mysql-data:/var/lib/mysql mysql:8.0

                        fi

                        echo "Verification de MySQL..."

                        READY=0

                        for i in $(seq 1 60); do

                            if docker exec mysql sh -c 'MYSQL_PWD="$MYSQL_PASSWORD" mysql -h 127.0.0.1 -u "$MYSQL_USER" "$MYSQL_DATABASE" -e "SELECT 1"' >/dev/null 2>&1; then
                                READY=1
                                break
                            fi

                            sleep 3

                        done

                        if [ "$READY" -ne 1 ]; then
                            echo "MySQL indisponible"
                            docker logs --tail 50 mysql
                            exit 1
                        fi

                        echo "MySQL est operationnel."
                    '''
                }
            }
        }

        stage('Deploy Backend') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    ),
                    usernamePassword(
                        credentialsId: 'mysql-credentials',
                        usernameVariable: 'MYSQL_USER',
                        passwordVariable: 'MYSQL_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin

                        docker pull "$REGISTRY_IMAGE"

                        if docker container inspect backend-app >/dev/null 2>&1; then

                            if [ "$(docker inspect -f '{{index .Config.Labels "project"}}' backend-app)" != "spring-boot-devops" ]; then
                                echo "Conflit : backend-app appartient a un autre projet."
                                exit 1
                            fi

                            docker stop backend-app
                            docker rm backend-app

                        fi

                        export SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/$MYSQL_DATABASE"
                        export SPRING_DATASOURCE_USERNAME="$MYSQL_USER"
                        export SPRING_DATASOURCE_PASSWORD="$MYSQL_PASSWORD"

                        docker run -d --name backend-app --label project=spring-boot-devops --network "$NETWORK_NAME" --restart unless-stopped -p 192.168.33.10:8083:8080 -e SPRING_DATASOURCE_URL -e SPRING_DATASOURCE_USERNAME -e SPRING_DATASOURCE_PASSWORD -e SPRING_JPA_HIBERNATE_DDL_AUTO=update "$REGISTRY_IMAGE"

                        docker logout
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "===== CONTENEURS DOCKER ====="

                    docker ps

                    echo "===== VERIFICATION HTTP ====="

                    READY=0

                    for i in $(seq 1 60); do

                        if curl --fail --silent --max-time 5 http://192.168.33.10:8083/entreprise/all; then
                            READY=1
                            break
                        fi

                        sleep 3

                    done

                    echo
                    echo "===== LOGS DU BACKEND ====="

                    docker logs backend-app

                    if [ "$READY" -ne 1 ]; then
                        echo "Le backend ne repond pas."
                        exit 1
                    fi

                    echo "===== ETAT FINAL ====="

                    docker ps

                    echo "Deploiement valide avec succes."
                '''
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
        }

        success {
            echo 'Pipeline CI/CD termine avec succes !'
        }

        failure {
            echo 'Echec du pipeline CI/CD. Consulter la console.'
        }
    }
}
