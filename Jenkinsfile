pipeline{
    agent any
    stages{
        stage('Build'){
            echo 'Building'
        }
        stage('Test'){
            echo 'Test'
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