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

    stages {

        stage('GIT') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Tests') {
            steps {
                sh 'mvn test'
            }
        }

        stage('SonarQube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    withCredentials([
                        string(
                            credentialsId: 'sonarqube-token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        script {
                            env.SONAR_EXIT_CODE = sh(
                                script: '''
                                    mvn sonar:sonar \
                                    -Dsonar.qualitygate.wait=true \
                                    -Dsonar.qualitygate.timeout=600
                                ''',
                                returnStatus: true
                            ).toString()
                        }
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                script {
                    if (env.SONAR_EXIT_CODE != '0') {
                        error 'Analyse ou Quality Gate en echec. Consulter les logs SonarQube.'
                    }

                    echo 'Quality Gate PASSED'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'

                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'
        }

        success {
            echo 'Pipeline SonarQube termine avec succes !'
        }

        failure {
            echo 'Pipeline bloque ou en echec.'
        }
    }
}
