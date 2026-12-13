properties([
    pipelineTriggers([
        [$class: 'GenericTrigger',
            genericVariables: [
                [key: 'git_ref', value: '$.ref']
            ],
            causeString: 'GitHub push to $git_ref',
            tokenCredentialId: 'homeserver-webhook-token',
            printContributedVariables: false,
            printPostContent: false,
            regexpFilterText: '$git_ref',
            regexpFilterExpression: '^refs/heads/main$'
        ]
    ])
])

pipeline {
    agent {
        label 'homeserver-deploy'
    }

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
    }

    stages {
        stage('Deploy HomeServer') {
            steps {
                checkout scm
                sh 'pwsh -NoLogo -NoProfile -File ./Deploy-HomeServer.ps1'
            }
        }
    }
}
