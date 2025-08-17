pipeline {
    agent any
    
    environment {
        // Definindo variáveis de ambiente para o pipeline
        NEWMAN_VERSION = 'latest'
        COLLECTION_FILE = 'ExercíciotestedeAPI.postman_collection.json'
        REPORT_DIR = 'newman-reports'
        HTML_REPORT = 'newman-report.html'
        JUNIT_REPORT = 'newman-report.xml'
    }
    
    stages {
        stage('Preparação do Ambiente') {
            steps {
                echo 'Iniciando preparação do ambiente para testes de API...'
                
                // Limpeza de relatórios anteriores
                script {
                    if (isUnix()) {
                        sh 'rm -rf ${REPORT_DIR} || true'
                        sh 'mkdir -p ${REPORT_DIR}'
                    } else {
                        bat 'if exist ${REPORT_DIR} rmdir /s /q ${REPORT_DIR}'
                        bat 'mkdir ${REPORT_DIR}'
                    }
                }
                
                // Verificação das ferramentas necessárias
                script {
                    if (isUnix()) {
                        sh 'node --version'
                        sh 'npm --version'
                        sh 'newman --version'
                    } else {
                        bat 'node --version'
                        bat 'npm --version'
                        bat 'newman --version'
                    }
                }
                
                echo 'Ambiente preparado com sucesso!'
            }
        }
        
        stage('Validação da Coleção') {
            steps {
                echo 'Validando arquivo de coleção Postman...'
                
                script {
                    if (isUnix()) {
                        sh 'test -f ${COLLECTION_FILE} && echo "Arquivo de coleção encontrado" || (echo "Arquivo de coleção não encontrado!" && exit 1)'
                    } else {
                        bat 'if exist ${COLLECTION_FILE} (echo Arquivo de coleção encontrado) else (echo Arquivo de coleção não encontrado! && exit 1)'
                    }
                }
                
                echo 'Validação da coleção concluída!'
            }
        }
        
        stage('Execução dos Testes de API') {
            steps {
                echo 'Executando testes de API com Newman...'
                
                script {
                    if (isUnix()) {
                        sh '''
                            newman run "${COLLECTION_FILE}" \\
                                --reporters cli,htmlextra,junit \\
                                --reporter-htmlextra-export "${REPORT_DIR}/${HTML_REPORT}" \\
                                --reporter-htmlextra-title "Relatório de Testes - Exercício EBAC" \\
                                --reporter-htmlextra-logs \\
                                --reporter-junit-export "${REPORT_DIR}/${JUNIT_REPORT}" \\
                                --timeout-request 30000 \\
                                --timeout-script 30000 \\
                                --bail \\
                                --color on
                        '''
                    } else {
                        bat '''
                            newman run "%COLLECTION_FILE%" ^
                                --reporters cli,htmlextra,junit ^
                                --reporter-htmlextra-export "%REPORT_DIR%\\%HTML_REPORT%" ^
                                --reporter-htmlextra-title "Relatório de Testes - Exercício EBAC" ^
                                --reporter-htmlextra-logs ^
                                --reporter-junit-export "%REPORT_DIR%\\%JUNIT_REPORT%" ^
                                --timeout-request 30000 ^
                                --timeout-script 30000 ^
                                --bail ^
                                --color on
                        '''
                    }
                }
                
                echo 'Execução dos testes concluída!'
            }
        }
        
        stage('Análise dos Resultados') {
            steps {
                echo 'Analisando resultados dos testes...'
                
                script {
                    // Verificar se os relatórios foram gerados
                    if (isUnix()) {
                        sh 'ls -la ${REPORT_DIR}/'
                    } else {
                        bat 'dir ${REPORT_DIR}'
                    }
                }
                
                echo 'Análise dos resultados concluída!'
            }
        }
        
        stage('Publicação de Relatórios') {
            steps {
                echo 'Publicando relatórios de testes...'
                
                // Publicar relatório HTML
                publishHTML([
                    allowMissing: false,
                    alwaysLinkToLastBuild: true,
                    keepAll: true,
                    reportDir: env.REPORT_DIR,
                    reportFiles: env.HTML_REPORT,
                    reportName: 'Relatório HTML - Testes de API',
                    reportTitles: 'Exercício EBAC - Testes de API'
                ])
                
                // Publicar resultados de testes JUnit
                publishTestResults([
                    testResultsPattern: "${env.REPORT_DIR}/${env.JUNIT_REPORT}",
                    mergeResults: true,
                    failOnError: true
                ])
                
                echo 'Relatórios publicados com sucesso!'
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline de testes de API finalizado.'
            
            // Arquivar artefatos importantes
            archiveArtifacts artifacts: "${env.REPORT_DIR}/**/*", 
                           fingerprint: true, 
                           allowEmptyArchive: true
            
            // Limpeza de arquivos temporários se necessário
            script {
                if (isUnix()) {
                    sh 'echo "Limpeza concluída"'
                } else {
                    bat 'echo Limpeza concluída'
                }
            }
        }
        
        success {
            echo '✅ Pipeline executado com sucesso! Todos os testes passaram.'
            
            // Notificação de sucesso (opcional - requer configuração de plugins)
            script {
                try {
                    // Exemplo de notificação por email (requer plugin Email Extension)
                    // emailext (
                    //     subject: "✅ Testes de API - Sucesso - Build #${env.BUILD_NUMBER}",
                    //     body: "Os testes de API foram executados com sucesso!\n\nBuild: ${env.BUILD_URL}",
                    //     to: "${env.CHANGE_AUTHOR_EMAIL}"
                    // )
                    echo 'Notificações de sucesso enviadas (se configuradas)'
                } catch (Exception e) {
                    echo "Erro ao enviar notificação: ${e.getMessage()}"
                }
            }
        }
        
        failure {
            echo '❌ Pipeline falhou! Verifique os logs e relatórios para mais detalhes.'
            
            // Notificação de falha (opcional - requer configuração de plugins)
            script {
                try {
                    // Exemplo de notificação por email (requer plugin Email Extension)
                    // emailext (
                    //     subject: "❌ Testes de API - Falha - Build #${env.BUILD_NUMBER}",
                    //     body: "Os testes de API falharam!\n\nVerifique os logs: ${env.BUILD_URL}console",
                    //     to: "${env.CHANGE_AUTHOR_EMAIL}"
                    // )
                    echo 'Notificações de falha enviadas (se configuradas)'
                } catch (Exception e) {
                    echo "Erro ao enviar notificação: ${e.getMessage()}"
                }
            }
        }
        
        unstable {
            echo '⚠️ Pipeline instável! Alguns testes podem ter falhado.'
        }
        
        aborted {
            echo '🛑 Pipeline foi abortado pelo usuário.'
        }
    }
}

