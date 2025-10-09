pipeline {
  agent any
  stages{
    stage('Checkout'){ steps { git url: 'https://github.com/Anime1102/phase1.git' } }
    stage('Build'){ steps { sh 'make build' } }
    stage('Test'){  steps { sh 'make test' } }
    stage('Archive'){ steps { archiveArtifacts artifacts: 'target/*.jar' } }
  }
  post { failure { mail to: 'team@example.com', subject: "Build failed", body: "see ${env.BUILD_URL}" } }
}
