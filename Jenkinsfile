pipeline {
    agent any

    environment {
        BUCKET = "sandra-reto3"
    }

    stages {
        // stage('Checkout') {
        //     steps {
        //         echo 'Clonando el repositorio...'
        //         git credentialsId: 'Jenkins_Token', url: 'https://github.com/sndrlzbth/reto_3.git'
        //     }
        // }
        

        stage('Install Dependencies') {
            steps {
                echo 'Instalando dependencias...'
                sh 'npm install'
            }
        }

        // stage('Run Tests') {
        //     steps {
        //         echo 'Ejecutando pruebas...'
        //         sh 'npm test'
        //     }
        // }

        stage('Deploy to S3') {
            steps {
                echo 'Desplegando a S3...'
                withAWS(credentials: 'sandra', region: 'us-east-1') {
                    sh 'aws s3 sync . s3://$BUCKET'
                    sh 'aws s3 ls s3://$BUCKET'
                }
            }
        }
    }

    post {
        success {
            echo 'Despliegue exitoso!'
        }
        failure {
            echo 'Despliegue fallido.'
        }
    }
}
