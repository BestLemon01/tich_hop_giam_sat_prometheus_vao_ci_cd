pipeline {
    agent any

    stages {
        stage('Validate Config') {
            steps {
                echo '=== Kiểm tra cú pháp prometheus.yml bằng promtool ==='
                sh '''
                    docker run --rm --entrypoint promtool \
                        -v "${WORKSPACE}/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
                        prom/prometheus:v2.48.0 \
                        check config /etc/prometheus/prometheus.yml
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo '=== Cấu hình hợp lệ -> Tiến hành reload/restart Prometheus ==='
                sh 'docker restart prometheus'
            }
        }
    }

    post {
        failure {
            echo '❌ Cấu hình Prometheus không hợp lệ! Pipeline đã dừng an toàn trước bước Deploy.'
        }
    }
}
