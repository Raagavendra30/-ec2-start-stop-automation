
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        AWS_REGION = 'ap-south-1'
        INSTANCE_ID = 'i-0dd5be8936acdef63'
    }

    stages {

        stage('Check EC2 Status') {
            steps {
                script {

                    echo "Checking EC2 instance status..."

                    def currentState = sh(
                        script: """
                            aws ec2 describe-instances \
                            --instance-ids ${INSTANCE_ID} \
                            --region ${AWS_REGION} \
                            --query 'Reservations[0].Instances[0].State.Name' \
                            --output text
                        """,
                        returnStdout: true
                    ).trim()

                    echo "Current EC2 State: ${currentState}"

                    if (currentState == 'running') {

                        env.DESIRED_STATE = 'stopped'

                    } else if (currentState == 'stopped') {

                        env.DESIRED_STATE = 'running'

                    } else {

                        error("EC2 is currently ${currentState}. Cannot perform toggle operation.")

                    }

                    echo "Desired EC2 State: ${env.DESIRED_STATE}"
                }
            }
        }

        stage('Execute EC2 Operation') {
            steps {

                script {

                    if (env.DESIRED_STATE == 'stopped') {

                        echo "Stopping EC2 instance..."

                        sh """
                            aws ec2 stop-instances \
                            --instance-ids ${INSTANCE_ID} \
                            --region ${AWS_REGION}
                        """

                    } else {

                        echo "Starting EC2 instance..."

                        sh """
                            aws ec2 start-instances \
                            --instance-ids ${INSTANCE_ID} \
                            --region ${AWS_REGION}
                        """

                    }
                }
            }
        }

        stage('Verify EC2 Status') {
            steps {

                script {

                    def waiter = env.DESIRED_STATE == 'stopped'
                        ? 'instance-stopped'
                        : 'instance-running'

                    echo "Waiting for EC2 to reach ${env.DESIRED_STATE}..."

                    sh """
                        aws ec2 wait ${waiter} \
                        --instance-ids ${INSTANCE_ID} \
                        --region ${AWS_REGION}
                    """

                    echo "EC2 reached ${env.DESIRED_STATE} successfully."
                }
            }
        }
    }

    post {

        success {
            echo 'SUCCESS: EC2 automation completed successfully!'
        }

        failure {
            echo 'FAILURE: EC2 automation failed. Check console output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
