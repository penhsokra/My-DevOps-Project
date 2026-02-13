pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // This pulls your code from GitHub
                git 'https://github.com/penhsokra/My-DevOps-Project.git'
            }
        }
        
        stage('Check Ansible') {
            steps {
                // Verifies Ansible is installed on your Rocky Linux
                sh 'ansible --version'
            }
        }

        stage('Deploy Local') {
            steps {
                // This runs your playbook
                // Note: Ensure your playbook.yml exists in your repo
                sh 'ansible-playbook -i localhost, -c local deployment/playbook.yml'
            }
        }
    }
}
