pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        APP_NAME = '386gpt'
        BACKEND_HOST = 'web1'
        HERMES_HOST = 'crash'
        BACKEND_ORIGIN = 'https://api-386gpt.truvis.co'
        FRONTEND_ORIGIN = 'https://386gpt.truvis.co'
        VITE_API_URL = 'https://386gpt.truvis.co'
        ETCD_ENV_FILE = '/etc/etcd/jenkins.env'
        ETCD_PREFIX = '/prod/386gpt'
        SHARED_ETCD_PREFIX = '/prod/truvis.co'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify') {
            parallel {
                stage('Backend') {
                    steps {
                        dir('backend') {
                            sh 'go test ./...'
                            sh 'go vet ./...'
                            sh 'cd ../deploy/isolation/proxy && go test ./...'
                        }
                    }
                }
                stage('Frontend') {
                    steps {
                        dir('frontend') {
                            sh 'npm ci'
                            sh 'npm run lint'
                            sh 'npm run test:access'
                            sh 'npm run build'
                        }
                    }
                }
            }
        }

        stage('Build backend') {
            when { branch 'master' }
            steps {
                sh '''
                    set -eu
                    mkdir -p .deploy/release
                    cd backend
                    CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o ../.deploy/release/386gpt .
                    cd ..
                    cp deploy/production/386gpt.service .deploy/release/
                    cp deploy/production/api-386gpt.truvis.co.nginx.conf .deploy/release/
                    cp deploy/production/install-release.sh .deploy/release/
                    chmod 0755 .deploy/release/install-release.sh
                '''
            }
        }

        stage('Prepare secrets') {
            when { branch 'master' }
            steps {
                sh '''
                    set +x
                    sh deploy/jenkins/render-production-config.sh .deploy/release/secrets
                '''
            }
        }

        stage('Deploy Hermes runtime') {
            when { branch 'master' }
            steps {
                sh '''
                    set -eu
                    runtime_stage="/tmp/386gpt-runtime-${BUILD_NUMBER}-$(git rev-parse --short=12 HEAD)"
                    cleanup_runtime() {
                        ssh -o BatchMode=yes "$HERMES_HOST" "rm -rf '$runtime_stage'" >/dev/null 2>&1 || true
                    }
                    trap cleanup_runtime EXIT HUP INT TERM
                    tar --exclude=__pycache__ --exclude='._*' -czf .deploy/hermes-runtime.tar.gz deploy/isolation deploy/hermes-gateway deploy/production/patch-hermes-runtime.py
                    ssh -o BatchMode=yes "$HERMES_HOST" "mkdir -m 700 '$runtime_stage'"
                    scp -q .deploy/hermes-runtime.tar.gz "$HERMES_HOST:$runtime_stage/runtime.tar.gz"
                    ssh -o BatchMode=yes "$HERMES_HOST" "set -eu; cd '$runtime_stage'; tar -xzf runtime.tar.gz; sh deploy/isolation/update-runtime.sh"
                '''
            }
        }

        stage('Deploy backend') {
            when { branch 'master' }
            steps {
                sh '''
                    set -eu
                    release_id="${BUILD_NUMBER}-$(git rev-parse --short=12 HEAD)"
                    remote_stage="/tmp/386gpt-${release_id}"
                    cleanup_remote() {
                        ssh -o BatchMode=yes "$BACKEND_HOST" "rm -rf '$remote_stage'" >/dev/null 2>&1 || true
                    }
                    trap cleanup_remote EXIT HUP INT TERM
                    ssh -o BatchMode=yes "$BACKEND_HOST" "mkdir -m 700 '$remote_stage'"
                    scp -pqr .deploy/release/. "$BACKEND_HOST:$remote_stage/"
                    ssh -o BatchMode=yes "$BACKEND_HOST" "set -e; trap 'rm -rf \"$remote_stage\"' EXIT; sudo '$remote_stage/install-release.sh' '$release_id' '$remote_stage'"
                '''
            }
        }

        stage('Configure Cloudflare') {
            when { branch 'master' }
            steps {
                sh '''
                    set +x
                    sh deploy/jenkins/with-cloudflare-env.sh node deploy/cloudflare/ensure-api-dns.mjs api-386gpt.truvis.co web1
                    sh deploy/jenkins/with-access-env.sh sh deploy/jenkins/with-cloudflare-env.sh node deploy/cloudflare/configure-api-oauth.mjs
                '''
            }
        }

        stage('Deploy frontend') {
            when { branch 'master' }
            steps {
                dir('frontend') {
                    sh '''
                        set +x
                        test -f dist/client/index.html
                        grep -R --quiet "386gpt.truvis.co" dist/client/assets
                        ACCESS_ENV_FILE=../.deploy/release/secrets/access.env sh ../deploy/jenkins/with-access-env.sh sh ../deploy/jenkins/deploy-frontend.sh
                    '''
                }
            }
        }

        stage('Smoke test') {
            when { branch 'master' }
            steps {
                sh '''
                    set -eu
                    set +x
                    set -a
                    . .deploy/release/secrets/access.env
                    set +a
                    curl_public() {
                        url=$1
                        curl --fail --silent --show-error --connect-timeout 10 --max-time 15 -H "CF-Access-Client-Id: $CF_ACCESS_CLIENT_ID" -H "CF-Access-Client-Secret: $CF_ACCESS_CLIENT_SECRET" "$url"
                    }

                    wait_for_url() {
                        url=$1
                        attempts=0
                        until curl_public "$url" >/dev/null; do
                            attempts=$((attempts + 1))
                            if [ "$attempts" -ge 120 ]; then
                                echo "$url did not become ready." >&2
                                exit 1
                            fi
                            echo "Waiting for $url ($attempts/120)..."
                            sleep 5
                        done
                    }

                    wait_for_url "$BACKEND_ORIGIN/health"
                    wait_for_url "$FRONTEND_ORIGIN/"
                    # /api/runtime requires a signed-in account, so /health covers backend readiness.
                    curl_public "$FRONTEND_ORIGIN/" | grep --quiet '<title>386GPT // Terminal AI</title>'
                    # Cloudflare Access strips the service-token headers at the edge,
                    # so run the authenticated smoke through a local tunnel to the API.
                    tunnel_port="$(python3 -c 'import socket; s=socket.socket(); s.bind(("127.0.0.1",0)); print(s.getsockname()[1]); s.close()')"
                    ssh -o BatchMode=yes -o ExitOnForwardFailure=yes -N -L "127.0.0.1:${tunnel_port}:127.0.0.1:20386" "$BACKEND_HOST" &
                    tunnel_pid=$!
                    cleanup_tunnel() { kill "$tunnel_pid" 2>/dev/null || true; wait "$tunnel_pid" 2>/dev/null || true; }
                    trap cleanup_tunnel EXIT HUP INT TERM
                    for attempt in $(seq 1 30); do
                        if curl --fail --silent "http://127.0.0.1:${tunnel_port}/health" >/dev/null; then break; fi
                        if [ "$attempt" -eq 30 ]; then
                            echo "SSH tunnel to backend did not become ready." >&2
                            exit 1
                        fi
                        sleep 1
                    done
                    node deploy/smoke/websocket.mjs "http://127.0.0.1:${tunnel_port}"
                '''
            }
        }
    }

    post {
        always {
            sh '''
                set +x
                if [ -d .deploy/release/secrets ]; then
                    find .deploy/release/secrets -type f -exec shred -u {} + 2>/dev/null || true
                fi
                rm -rf .deploy
            '''
        }
    }
}
