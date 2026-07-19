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
        
        stage('Setup UV') {
            steps {
                sh '''
                echo "Installing UV..."
                curl -LsSf https://astral.sh/uv/install.sh | sh
                export PATH="$HOME/.cargo/bin:$PATH"
                uv --version
                echo "✓ UV installed"
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    export PATH="$HOME/.cargo/bin:$PATH"
                    echo "Installing dependencies with UV..."
                    export PYTHON_VERSION="3.14"
                    uv pip install --python ${PYTHON_VERSION} -r requirements.txt
                    echo "✓ Dependencies installed"
                '''
            }
        }
        
        stage('Run Tests') {
            steps {
                sh '''
                    export PATH="$HOME/.cargo/bin:$PATH"
                    echo "Running tests..."
                    uv pip install pytest pytest-cov
                    python -m pytest --cov=. --cov-report=xml
                    echo "✓ Tests passed"
                '''
            }
        }
        
        stage('Build') {
            steps {
                sh '''
                    export PATH="$HOME/.cargo/bin:$PATH"
                    echo "Building production artifact..."
                    uv pip install build
                    python -m build
                    echo "✓ Build complete"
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
                        git push origin main || git push origin master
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