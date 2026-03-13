pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'hello this is a pipeline project'
            }
        }
        
        stage('Verify index.html') {
            steps {
                script {
                    if (fileExists('index.html')) {
                        echo 'index.html found - Test PASSED'
                    } else {
                        echo 'index.html NOT found - Test FAILED'
                        error('index.html is missing from the repository')
                    }
                }
            }
        }
        
        stage('Trigger Next Pipeline') {
            steps {
                echo 'Passing the baton to Pipeline-B...'
                build job: 'Pipeline-B', wait: false
            }
        }
    }
}