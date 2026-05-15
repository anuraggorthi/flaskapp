pipeline {
    agent any

    stages{
        stage('Deploy') {
            steps {
                 bat '''
                 echo "========deploying========"
                 start /B python userresource.py   
                '''
            }
        }
    }
}