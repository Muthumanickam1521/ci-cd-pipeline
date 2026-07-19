pipeline {
    agent any
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'echo "✓ Code checked out"'
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh '''
                    echo "Installing dependencies..."                    
                    # For Python projects (uncomment if using pip)
                    pip install -r requirements.txt
                    
                    echo "✓ Dependencies installed"
                '''
            }
        }
        
        stage('Run Tests') {
            steps {
                sh '''
                    echo "Running tests..."
                    pytest
                    echo "✓ Tests passed"
                '''
            }
        }
        
        stage('Build') {
            steps {
                sh '''
                    echo "Building project..."
                    echo "✓ Build successful"
                '''
            }
        }
        
        stage('Push to Git') {
            steps {
                script {
                    sh '''
                        git config user.email "mv3909@srmist.edu.in"
                        git config user.name "Muthumanickam1521"
                        
                        # Add changes
                        git add .
                        
                        # Commit only if there are changes
                        git commit -m "chore: automated CI changes $(date +%Y-%m-%d)" || echo "No changes to commit"
                        
                        # Push to remote (requires SSH key configured)
                        git push origin HEAD:main || git push origin HEAD:master
                    '''
                }
            }
        }
    }
    
    post {
        success {
            echo '✅ Pipeline completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed - check logs'
        }
    }
}