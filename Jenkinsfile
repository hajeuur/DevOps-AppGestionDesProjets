pipeline {
    agent any

    tools {
        jdk   'JDK21'
        maven 'M3'
    }

    triggers {
        githubPush()
        pollSCM('H/2 * * * *')
    }

    environment {
        SPRING_DATASOURCE_URL      = 'jdbc:mysql://localhost:3307/test_db?createDatabaseIfNotExist=true'
        SPRING_DATASOURCE_USERNAME = 'root'
        SPRING_DATASOURCE_PASSWORD = 'root'
        IMAGE_NAME = 'hejerdh/gestion-projets-back'
        IMAGE_TAG  = "${BUILD_NUMBER}"
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {

        stage('Checkout GitHub') {
            steps {
                echo 'Recuperation du projet depuis GitHub'
                checkout scm
                sh 'git log -1 --oneline'
            }
        }

        stage('Demarrer MySQL (tests)') {
            steps {
                sh '''
                    if docker ps --format '{{.Names}}' | grep -q '^mysql-ci$'; then
                        echo "MySQL deja demarre"
                    else
                        docker rm -f mysql-ci >/dev/null 2>&1 || true
                        docker run -d --name mysql-ci \
                            -e MYSQL_ROOT_PASSWORD=root \
                            -e MYSQL_DATABASE=test_db \
                            -p 3307:3306 mysql:8.0
                    fi
                    echo "Attente de MySQL..."
                    for i in $(seq 1 40); do
                        if docker exec mysql-ci mysql -uroot -proot -h127.0.0.1 -e "SELECT 1" >/dev/null 2>&1; then
                            echo "MySQL pret"
                            exit 0
                        fi
                        sleep 3
                    done
                    echo "MySQL n'a pas demarre"
                    exit 1
                '''
            }
        }

        stage('Tests unitaires') {
            steps {
                dir('backend') {
                    sh 'mvn -B clean test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('sonarqube') {
                        sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=gestion-projets-back -Dsonar.projectName=gestion-projets-back'
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Livrable (target)') {
            steps {
                dir('backend') {
                    sh 'mvn -B package -DskipTests'
                    sh 'ls -lh target/*.jar'
                }
            }
            post {
                success {
                    archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG -t $IMAGE_NAME:latest .'
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push $IMAGE_NAME:$IMAGE_TAG
                        docker push $IMAGE_NAME:latest
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker rm -f mysql-ci >/dev/null 2>&1 || true'
            sh 'docker logout || true'
        }
        success {
            echo 'Build OK : analyse SonarQube + Quality Gate passes, image poussee'
        }
        failure {
            echo 'Build en echec : consulter la Console Output'
        }
    }
}
