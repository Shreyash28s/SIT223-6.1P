pipeline {
    agent any
    // These environment paths can be set to anything because they are just for printing sake and we wont be pulling anything. 
    environment {
    DIRECTORY_PATH = "/mnt/c/Users/shrey/OneDrive/Documents/University/Y2T1/SIT223 Professional Practice/6.1P/SIT223-6.1P"
    TESTING_ENVIRONMENT = "TestEnv"
    PRODUCTION_ENVIRONMENT = "Shreyash"
    }


    stages {
        stage('Build') {
            steps {
                echo "Fetch the source code from the directory path specified by the environment variable: ${DIRECTORY_PATH}"
                echo "Compile the code and generate any necessary artefacts"
            }
        }

        stage('Test') {
            steps {
                echo "Unit tests"
                echo "Integration tests"
            }
        }

        stage('Code Quality Check') {
            steps {
                echo "Check the quality of the code"
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploy the application to a testing environment specified by the environment variable: ${TESTING_ENVIRONMENT}"
            }
        }

        stage('Approval') {
            steps {
                echo "Waiting for manual approval..."
                sleep(time: 10, unit: "SECONDS")
            }
        }

        stage('Deploy to Production') {
            steps {
                echo "Deploying the application to the production environment: ${PRODUCTION_ENVIRONMENT}"
            }
        }
    }
}
