pipeline {
  agent any
  tools { 
        maven 'Maven_3_8_4'  
    }
   stages{
    stage('CompileandRunSonarAnalysis') {
            steps {	
		sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=gbuggywebapp -Dsonar.organization=gbuggywebapp -Dsonar.host.url=https://sonarcloud.io -Dsonar.token=4e3ebbe5023a7ceb7e6511e08d18767fbc7125eb'
			}
        } 
  }
}
