pipeline {
    agent any

    tools {
        // Jenkins 'Manage Jenkins' -> 'Tools' lo nuvvu icchina Maven name ikkada undali
        maven 'Maven3' 
        jdk 'JAVA'
    }

    stages {
        stage('Git Checkout') {
            steps {
                // Nee Repo URL and Branch ikkada check chesuko
                git branch: 'main', url: 'https://github.com/shivajb/jenkins-auto.git'
            }
        }

        stage('Maven Clean & Compile') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Run Unit Tests') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build Artifact (JAR)') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }
        
        stage('Archive Artifacts') {
            steps {
                // Build ayina JAR file ni Jenkins lo save chestundi
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Abba Sairam! Pipeline successfully run ayyindi.'
        }
        failure {
            echo 'Ayyo! Pipeline fail ayyindi. Logs check cheyi.'
        }
    }
}
