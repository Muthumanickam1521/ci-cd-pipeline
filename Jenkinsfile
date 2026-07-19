pipeline {
    agent any
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
        timeout(time: 1, unit: 'HOURS')
    }
    
    environment {
        PYTHON_VERSION = '3.12'
        PATH = "${PATH}:${HOME}/.cargo/bin"
        VENV_DIR = 'venv'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo "📥 Checking out code..."
                checkout scm
                sh 'git log -1 --oneline'
                echo "✓ Code checked out"
            }
        }
        
        stage('Setup UV & Venv') {
            steps {
                echo "⚙️  Setting up UV package manager..."
                sh '''
                    # Install UV if not exists
                    if ! command -v uv &> /dev/null; then
                        echo "Installing UV..."
                        curl -LsSf https://astral.sh/uv/install.sh | sh
                    fi
                    
                    export PATH="$HOME/.cargo/bin:$PATH"
                    uv --version
                    
                    # Create virtual environment
                    echo "Creating Python ${PYTHON_VERSION} virtual environment..."
                    uv venv ${VENV_DIR} --python ${PYTHON_VERSION}
                    
                    echo "✓ UV and venv ready"
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                echo "📦 Installing dependencies..."
                sh '''
                    export PATH="$HOME/.cargo/bin:$PATH"
                    . ${VENV_DIR}/bin/activate
                    
                    echo "Upgrading pip..."
                    pip install --upgrade pip setuptools wheel
                    
                    echo "Installing project dependencies..."
                    if [ -f "requirements.txt" ]; then
                        uv pip install -r requirements.txt
                    fi
                    
                    if [ -f "requirements-dev.txt" ]; then
                        uv pip install -r requirements-dev.txt
                    fi
                    
                    echo "✓ Dependencies installed"
                '''
            }
        }

        stage('Code Quality') {
            steps {
                echo "🔍 Running code quality checks..."
                sh '''
                    export PATH="$HOME/.cargo/bin:$PATH"
                    . ${VENV_DIR}/bin/activate
                    
                    echo "Installing linting tools..."
                    uv pip install flake8 black isort pylint
                    
                    echo "Running flake8..."
                    python -m flake8 . --max-line-length=100 --exclude=venv,build,dist || true
                    
                    echo "Checking black formatting..."
                    python -m black --check . || true
                    
                    echo "Checking import sorting..."
                    python -m isort --check-only . || true
                    
                    echo "✓ Code quality checks complete"
                '''
            }
        }

        stage('Run Tests') {
            steps {
                echo "🧪 Running unit tests..."
                sh '''
                    export PATH="$HOME/.cargo/bin:$PATH"
                    . ${VENV_DIR}/bin/activate
                    
                    echo "Installing test dependencies..."
                    uv pip install pytest pytest-cov pytest-xdist
                    
                    echo "Running pytest with coverage..."
                    python -m pytest tests/ \
                        --cov=. \
                        --cov-report=xml \
                        --cov-report=html \
                        --junitxml=test-results.xml \
                        -v --tb=short || true
                    
                    echo "✓ Tests completed"
                '''
            }
        }

        stage('Security Scanning') {
            steps {
                echo "🔐 Running security checks..."
                sh '''
                    export PATH="$HOME/.cargo/bin:$PATH"
                    . ${VENV_DIR}/bin/activate
                    
                    echo "Installing security tools..."
                    uv pip install bandit safety
                    
                    echo "Running bandit (code security)..."
                    python -m bandit -r . -ll || true
                    
                    echo "Checking for vulnerable dependencies..."
                    python -m safety check --json || true
                    
                    echo "✓ Security scan complete"
                '''
            }
        }
        
        stage('Build Artifact') {
            steps {
                echo "🔨 Building production artifact..."
                sh '''
                    export PATH="$HOME/.cargo/bin:$PATH"
                    . ${VENV_DIR}/bin/activate
                    
                    echo "Installing build tools..."
                    uv pip install build wheel twine
                    
                    echo "Building distribution..."
                    python -m build
                    
                    ls -lah dist/
                    echo "✓ Build complete"
                '''
            }
        }

        stage('Generate Reports') {
            steps {
                echo "📊 Generating test reports..."
                sh '''
                    export PATH="$HOME/.cargo/bin:$PATH"
                    . ${VENV_DIR}/bin/activate
                    
                    echo "Coverage report generated at: htmlcov/index.html"
                    echo "Test results: test-results.xml"
                '''
            }
        }
        
        stage('Push to Git') {
            when {
                anyOf {
                    branch 'main'
                    branch 'master'
                }
            }
            steps {
                echo "📤 Pushing changes to Git..."
                script {
                    sh '''
                        git config user.email "mv3909@srmist.edu.in"
                        git config user.name "Muthumanickam1521"
                        
                        # Add only relevant files
                        git add -A || true
                        
                        # Commit if there are changes
                        git commit -m "chore: CI automated build - $(date +%Y-%m-%d\ %H:%M:%S)" || echo "No changes to commit"
                        
                        # Get current branch
                        BRANCH=$(git rev-parse --abbrev-ref HEAD)
                        echo "Pushing to origin/$BRANCH..."
                        
                        # Push to remote
                        git push origin ${BRANCH}
                        
                        echo "✓ Push complete"
                    '''
                }
            }
        }

        stage('Cleanup') {
            steps {
                echo "🧹 Cleaning up workspace..."
                sh '''
                    echo "Removing temporary files..."
                    rm -rf .pytest_cache __pycache__ .coverage || true
                    
                    echo "✓ Cleanup complete"
                '''
            }
        }
    }
    
    post {
        always {
            echo "📋 Archiving reports..."
            
            // Archive test results
            junit 'test-results.xml' || true
            
            // Archive coverage report
            publishHTML([
                reportDir: 'htmlcov',
                reportFiles: 'index.html',
                reportName: 'Coverage Report',
                keepAll: true
            ]) || true
            
            // Archive build artifacts
            archiveArtifacts artifacts: 'dist/**', 
                             allowEmptyArchive: true || true
        }
        
        success {
            echo '✅ Pipeline SUCCEEDED!'
            sh 'echo "Build completed at $(date)"'
        }
        
        failure {
            echo '❌ Pipeline FAILED!'
            sh 'echo "Build failed at $(date)"'
        }
        
        unstable {
            echo '⚠️  Pipeline UNSTABLE - some tests failed'
        }
    }
}