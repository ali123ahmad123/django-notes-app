@Library("Shared") _
pipeline{
    
    agent { label "jenkins"}
    
    stages{
        
        stage("Hello"){
            steps{
                script{
                    hello()
                }
            }
        }
        stage('Code') {
    steps {
        script {
            git branch: 'main',
                url: 'https://github.com/ali123ahmad123/django-notes-app.git'
        }
    }
}
        stage("Build"){
            steps{
                script{ 
                docker_build("notes-app","latest","ali123ahmad123")
                }
            }   
        }
        stage("Push to DockerHub"){
            steps{
                script{
                    docker_push("notes-app","latest","ali123ahmad123")
                }
            }
        }
        stage("Deploy"){
            steps{
                echo "This is Deploying the code"
                sh "docker compose down && docker compose up -d"
            }
        }
    }    
}
