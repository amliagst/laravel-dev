pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Laravel') {
            steps {
                script {
                    docker.image('php:8.2-cli').inside('-u root') {
                        sh '''
                            apt-get update
                            apt-get install -y git zip unzip curl

                            curl -sS https://getcomposer.org/installer | php
                            mv composer.phar /usr/local/bin/composer

                            composer install
                            cp .env.example .env || true
                            php artisan key:generate || true
                        '''
                    }
                }
            }
        }

        stage('Run Laravel') {
            steps {
                sh '''
                    docker rm -f laravel-app || true

                    docker run -d \
                        --name laravel-app \
                        -p 8000:8000 \
                        -v $WORKSPACE:/var/www/html \
                        -w /var/www/html \
                        php:8.2-cli \
                        php artisan serve --host=0.0.0.0 --port=8000
                '''
            }
        }
    }
}
