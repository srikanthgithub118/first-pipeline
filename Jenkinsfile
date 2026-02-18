 pipeline {
      agent any
      stages{
        stage('build') {
            steps{
                echo "Building the application,srikanth done some change"
               // sh "mvn package -Dskip.tests=true"
            }
        }
        stage('sonar'){
            steps{
                echo "Executing Sonar"
               // sh "mvn sonar:sonar"
            }
        }
        stage('DockerBuild'){
            steps{
                echo "Building Docker Image"
               // sh "docker build -txyz ."

            }
        }
      }
  }
