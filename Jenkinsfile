pipeline {
    agent any

    tools {
        maven 'MAven-1'
        jdk 'Java-17'
    }

    environment {
        MAVEN_SETTINGS = 'C:\\Users\\betsv\\.m2\\settings.xml'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/dipeshsuseelaraj/Banner.git'

                bat 'git rev-parse --short HEAD'
                bat 'git log -n 2 --oneline'
                bat 'findstr /N /C:"<packaging>pom</packaging>" pom.xml'
            }
        }

        stage('Validate & Install Parent POM') {
            steps {
                bat 'mvn clean install -s "%MAVEN_SETTINGS%"'
            }
        }

        stage('Publish Parent POM to Exchange') {
            steps {
                echo 'Publishing Parent POM to Anypoint Exchange'

                withCredentials([usernamePassword(
                    credentialsId: 'anypoint-creds',
                    usernameVariable: 'ANYPOINT_USR',
                    passwordVariable: 'ANYPOINT_PSW'
                )]) {

                    bat '''
                    mvn deploy -s "%MAVEN_SETTINGS%" ^
                    -DskipTests ^
                    -Danypoint.clientId=%ANYPOINT_USR% ^
                    -Danypoint.clientSecret=%ANYPOINT_PSW% ^
                    -e
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Banner Parent POM pipeline succeeded.'
        }

        failure {
            echo 'Banner Parent POM pipeline failed. Check Console Output.'
        }
    }
}