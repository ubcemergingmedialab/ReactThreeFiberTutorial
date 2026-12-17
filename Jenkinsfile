pipeline {
    agent { label 'linux' }
    tools {
        // Node 22 is the current LTS
        nodejs '22'
    }

    options {
        // Stop a hung install from holding an executor
        timeout(time: 15, unit: 'MINUTES')
        // Same retention as the Unity Jenkinsfiles
        buildDiscarder(logRotator(numToKeepStr: '5', artifactNumToKeepStr: '1'))
    }

    environment {
        // Create React App 4 uses webpack 4, whose MD4 hashing needs the legacy OpenSSL provider on Node 17+
        NODE_OPTIONS = '--openssl-legacy-provider'
        // yarn.lock is a v1 lock file, so use Yarn classic
        YARN_VERSION = '1.22.22'
    }

    stages {
        stage("Checkout"){
            steps {
                checkout scm
            }
        }
        stage("Install dependencies"){
            steps {
                // Yarn is not on the agents, so install a pinned Yarn into the workspace with npm.
                // This does not use Corepack, which newer Node versions no longer ship.
                sh '''
                    npm install --prefix "$WORKSPACE/.yarn-cli" --no-save --no-audit --no-fund "yarn@$YARN_VERSION"
                    export PATH="$WORKSPACE/.yarn-cli/node_modules/.bin:$PATH"
                    yarn --version
                    yarn install --frozen-lockfile
                '''
            }
        }
        stage("Build"){
            steps {
                sh '''
                    export PATH="$WORKSPACE/.yarn-cli/node_modules/.bin:$PATH"
                    yarn build
                '''
            }
        }
        stage("Archive"){
            steps {
                // Fingerprinting allows us to find where a build came from (ie archive files -> version)
                // allowEmptyArchive: false fails the build if no files match
                archiveArtifacts artifacts: 'build/**/*',
                                 fingerprint: true,
                                 allowEmptyArchive: false
            }
        }
    }
    post {
        cleanup {
            // Delete the whole workspace after every build, node_modules included, so the
            // agents don't run out of disk. cleanWs leaves the @tmp and @script folders next to
            // the workspace, so those are removed too. A cleanup problem never fails the build.
            catchError(buildResult: 'SUCCESS', stageResult: 'SUCCESS') {
                cleanWs(deleteDirs: true, notFailBuild: true)
                dir("${env.WORKSPACE}@tmp") { deleteDir() }
                dir("${env.WORKSPACE}@script") { deleteDir() }
            }
        }
    }
}
