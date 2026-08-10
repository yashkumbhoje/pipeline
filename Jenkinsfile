pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                echo 'Pulling application source code from GitHub...'
                git branch: 'main', url: 'https://github.com/yashkumbhoje/pipeline.git'
            }
        }

        stage('Validate Build') {
            steps {
                echo 'Validating application integrity...'
                bat 'if exist index.html (echo "File validation successful") else (exit 1)'
            }
        }

        stage('Deploy to Target Directory') {
            steps {
                echo 'Deploying live webpage to local web destination...'
                bat 'xcopy /Y index.html C:\\jenkins_site\\'
            }
        }
    }
}