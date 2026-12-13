
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        INSTANCE_ID = 'i-0dd5be8936acdef63'
    }

    stages {

        stage('Check EC2 Status') {
            steps {
                script {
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
                    } 
                    else if (currentState == 'stopped') {
                        env.DESIRED_STATE = 'running'
                    } 
                    else {
                        error("EC2 is in ${currentState} state. Cannot toggle.")
                    }

                    echo "Next EC2 State: ${env.DESIRED_STATE}"
                }
            }
        }

        stage('Execute EC2 Operation') {
            steps {
                sh """
                    if [ "${DESIRED_STATE}" = "stopped" ]; then
                        aws ec2 stop-instances \
                        --instance-ids ${INSTANCE_ID} \
                        --region ${AWS_REGION}
                    else
                        aws ec2 start-instances \
                        --instance-ids ${INSTANCE_ID} \
                        --region ${AWS_REGION}
                    fi
                """
            }
        }

        stage('Verify EC2 Status') {
            steps {
                sh """
                    aws ec2 wait ${DESIRED_STATE} \
                    --instance-ids ${INSTANCE_ID} \
                    --region ${AWS_REGION}
                """

                echo "EC2 operation completed successfully."
            }
        }
    }
}
