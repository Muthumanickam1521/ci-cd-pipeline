pipeline {
    agent any

    environment {
        VENV = ".venv"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install uv') {
            steps {
                sh '''
                    python3 -m pip install --upgrade pip
                    python3 -m pip install uv
                '''
            }
        }

        stage('Create Virtual Environment') {
            steps {
                sh '''
                    uv venv ${VENV}
                    . ${VENV}/bin/activate
                    python --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    . ${VENV}/bin/activate

                    if [ -f requirements.txt ]; then
                        uv pip install -r requirements.txt
                    fi
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    . ${VENV}/bin/activate

                    if [ -d tests ]; then
                        pytest || true
                    fi
                '''
            }
        }

        stage('Commit & Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'git-credentials',
                    usernameVariable: 'GIT_USERNAME',
                    passwordVariable: 'GIT_PASSWORD'
                )]) {

                    sh '''
                        git config user.name "Jenkins"
                        git config user.email "jenkins@example.com"

                        git add .

                        if ! git diff --cached --quiet; then
                            git commit -m "Automated update from Jenkins"

                            REPO_URL=$(git remote get-url origin | sed 's#https://##')

                            git push https://${GIT_USERNAME}:${GIT_PASSWORD}@${REPO_URL} HEAD:$(git rev-parse --abbrev-ref HEAD)
                        else
                            echo "No changes to commit."
                        fi
                    '''
                }
            }
        }
    }
}