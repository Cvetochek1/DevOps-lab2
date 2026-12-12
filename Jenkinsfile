pipeline {
    agent any

    stages {
        stage('Подготовка окружения') {
            steps {
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'run_playbook.yml',
                        inventory: 'hosts',
                        credentialsId: 'ansible-ssh-keys',
                        tags: 'prepare'
                    )
                }
            }
        }
        stage('Запуск приложений') {
            steps {
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'run_playbook.yml',
                        inventory: 'hosts',
                        credentialsId: 'ansible-ssh-keys',
                        tags: 'deploy'
                    )
                }
            }
        }
    }
}