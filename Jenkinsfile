
pipeline {
    agent any

    tools {
        maven 'M3'
    }

    environment {
        NEXUS_URL = 'http://lab7-nexus:8081/repository/maven-snapshots/'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                dir('sample-java-app') {
                    sh 'mvn clean compile'
                }
            }
        }

        stage('Test') {
            steps {
                dir('sample-java-app') {
                    sh 'mvn test'
                }
            }
            post {
                always {
                    dir('sample-java-app') {
                        junit 'target/surefire-reports/*.xml'
                    }
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('sample-java-app') {
                    withSonarQubeEnv('SonarQube') {
                        withCredentials([
                            string(
                                credentialsId: 'sonar-token',
                                variable: 'SONAR_TOKEN'
                            )
                        ]) {
                            sh '''
                                mvn org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar \
                                  "-Dsonar.projectKey=devops-lab7" \
                                  "-Dsonar.projectName=DevOps Lab 7" \
                                  "-Dsonar.token=$SONAR_TOKEN"
                            '''
                        }
                    }
                }
            }
        }

        stage('Package') {
            steps {
                dir('sample-java-app') {
                    sh 'mvn package -DskipTests'
                    archiveArtifacts artifacts: 'target/*.jar',
                                     fingerprint: true
                }
            }
        }

        stage('Publish to Nexus') {
            steps {
                dir('sample-java-app') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'nexus-credentials',
                            usernameVariable: 'NEXUS_USERNAME',
                            passwordVariable: 'NEXUS_PASSWORD'
                        )
                    ]) {
                        configFileProvider([
                            configFile(
                                fileId: 'maven-settings-nexus',
                                variable: 'MAVEN_SETTINGS'
                            )
                        ]) {
                            sh '''
                                mvn deploy:deploy-file \
                                  -s "$MAVEN_SETTINGS" \
                                  -DgroupId=com.devops.lab7 \
                                  -DartifactId=ci-demo \
                                  -Dversion=1.0.0-SNAPSHOT \
                                  -Dpackaging=jar \
                                  -Dfile=target/ci-demo-1.0.0-SNAPSHOT.jar \
                                  -Durl="$NEXUS_URL" \
                                  -DrepositoryId=nexus
                            '''
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'PIPELINE SUCCESS'
        }
        failure {
            echo 'PIPELINE FAILED - Check Console Output'
        }
        always {
            cleanWs()
        }
    }
}
