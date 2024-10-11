pipeline{
    agent any
    stages{
        stage('Build'){
            steps{echo 'Building'}
        }
        stage('Test'){
            steps{echo 'Test'}
        }
        stage('Deploy'){
            when {
                branch 'master'
            }
            steps{
                echo 'Deploy'
            }
        }
    }
}