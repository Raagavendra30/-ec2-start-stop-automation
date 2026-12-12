
pipeline {
    agent any

    parameters {
        choice(
            name: 'ACTION',
            choices: ['START', 'STOP'],
            description: 'Select EC2 operation'
        )

        string(
            name: 'INSTANCE_ID',
            defaultValue: 'i-0b03d7be9976a0026',
            description: 'Target EC2 instance ID'
        )

        string(
            name: 'AWS_REGION',
            defaultValue: 'ap-south-1',
            description: 'AWS Region'
        )
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
                echo 'Git repository checked out'
            }
        }

        stage('Validate Parameters') {
            steps {
                script {
                    if (!(params.INSTANCE_ID ==~ /^i-[0-9a-f]{8}([0-9a-f]{9})?$/)) {
                        error('Invalid EC2 instance ID')
                    }

                    if (!(params.AWS_REGION ==~ /^[a-z]{2}(-gov)?-[a-z]+-[0-9]+$/)) {
                        error('Invalid AWS region')
                    }
                }
            }
        }

        stage('Check AWS Access') {
            steps {
                sh '''
                    aws sts get-caller-identity
                '''
            }
        }

        stage('Start EC2') {
            when {
                expression {
                    params.ACTION == 'START'
                }
            }
            steps {
                sh '''
                    aws ec2 start-instances \
                      --instance-ids "$INSTANCE_ID" \
                      --region "$AWS_REGION"

                    aws ec2 wait instance-running \
                      --instance-ids "$INSTANCE_ID" \
                      --region "$AWS_REGION"
                '''

                echo 'EC2 instance started successfully'
            }
        }

        stage('Stop EC2') {
            when {
                expression {
                    params.ACTION == 'STOP'
                }
            }
            steps {
                sh '''
                    aws ec2 stop-instances \
                      --instance-ids "$INSTANCE_ID" \
                      --region "$AWS_REGION"

                    aws ec2 wait instance-stopped \
                      --instance-ids "$INSTANCE_ID" \
                      --region "$AWS_REGION"
                '''

                echo 'EC2 instance stopped successfully'
            }
        }

        stage('Verify EC2 Status') {
            steps {
                sh '''
                    aws ec2 describe-instances \
                      --instance-ids "$INSTANCE_ID" \
                      --region "$AWS_REGION" \
                      --query "Reservations[0].Instances[0].State.Name" \
                      --output text
                '''
            }
        }
    }

    post {
        success {
            echo 'EC2 automation completed successfully'
        }

        failure {
            echo 'EC2 automation failed. Check Jenkins console output.'
        }
    }
}
