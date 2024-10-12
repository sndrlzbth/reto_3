pipeline{
    agent any
    environment{
        BUCKET = "sandra-reto3"
    }
    stages{
        // stage('deploy to s3'){
        //     steps{echo 'Building'}
        // }
        // stage('Test'){
        //     steps{echo 'Test'}
        // }
        stage('Deploy to s3'){
            // when {
            //     branch 'master'
            // }
            steps{
                withAWS(credentials: 'sandra-aws', region: 'us-east-1') {
                    sh 'aws s3 sync . s3://$BUCKET '
                    sh 'aws s3 ls s3://$BUCKET '
                }
            }
        }
    }
}