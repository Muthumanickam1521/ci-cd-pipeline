pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup Python') {
            steps {
                sh '''
                    export PATH="$HOME/.local/bin:$PATH"

                    uv --version

                    uv venv .venv
                    . .venv/bin/activate

                    if [ -f requirements.txt ]; then
                        uv pip install -r requirements.txt
                    fi
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    . .venv/bin/activate

                    if [ -d tests ]; then
                        pytest
                    else
                        echo "No tests found."
                    fi
                '''
            }
        }
    }
}