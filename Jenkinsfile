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
                    url: 'https://github.com/dipeshsuseelaraj/Banner.git'

                bat 'git rev-parse --short HEAD'
                bat 'git log -n 2 --oneline'
                bat 'findstr /I /C:"<packaging>" pom.xml || echo No packaging element found in pom.xml'
            }
        }

        stage('Publish Parent POM to Exchange') {
            steps {
                echo 'Building and publishing Parent POM to Anypoint Exchange'

                withCredentials([usernamePassword(
                    credentialsId: 'anypoint-creds',
                    usernameVariable: 'ANYPOINT_USR',
                    passwordVariable: 'ANYPOINT_PSW'
                )]) {

                    bat '''
                    mvn clean deploy ^
                    -s "%MAVEN_SETTINGS%" ^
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