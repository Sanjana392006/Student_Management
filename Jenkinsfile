pipeline{
  agent any
  stages{
    stage('1. Checkout Source Code'){
      steps{
        echo "Checkout Source Code"
        checkout scm
      }
    }
    stage('2. Build and Excecute Scripts'){
      steps{
        echo "Running first.py"
        bat 'C:\\Users\\HP\\AppData\\Local\\Python\\bin\\python.exe first.py'
      }
    }
    stage('3. Code stsbility check'){
      steps{
        echo "Verifying pipeline excecuted "
        bat 'echo"python scripts Ececuted successfully"'
      }
    }
  }
    post{
      success{
        echo "success:CI pipeline Build Successfully"
      }
      failure{
        echo "failure: CI pipeline failed "
      }
    }
  }
