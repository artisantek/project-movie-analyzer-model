@Library('sharedlibrary')_

pipeline {
    environment {
        ecrRegistry = "070797855002.dkr.ecr.ap-south-1.amazonaws.com"
        imageName = "${ecrRegistry}/model"
        branchName = sh(script: 'echo $BRANCH_NAME | sed "s#/#-#"', returnStdout: true).trim()
        gitCommit = "${GIT_COMMIT[0..6]}"
        dockerTag = "${branchName}-${gitCommit}-${env.BUILD_NUMBER}"
        gitRepoURL = "https://github.com/artisantek/project-movie-analyzer-model.git"
    }
    agent {
        label 'agent'
    }
    parameters {
        booleanParam(
            name: 'DEPLOY_TO_PROD',
            defaultValue: false,
            description: 'Manual trigger only: enable to deploy master to PROD inactive Blue-Green slot'
        )
        string(
            name: 'PROD_IMAGE',
            defaultValue: '',
            description: 'Optional ECR tag or full repo:tag (e.g. master-abc1234-5). Skips Docker build/push when set.'
        )
    }
    stages {
        stage('Git Checkout') {
            steps {
                gitCheckout("$gitRepoURL", "$BRANCH_NAME", "githubCred")
            }
        }

        stage('Docker Build') {
            when { expression { !(env.BRANCH_NAME == 'master' && params.DEPLOY_TO_PROD && params.PROD_IMAGE?.trim()) } }
            steps {
                dockerImageBuild('$imageName', '$dockerTag')
            }
        }

        stage('Docker Push') {
            when { expression { !(env.BRANCH_NAME == 'master' && params.DEPLOY_TO_PROD && params.PROD_IMAGE?.trim()) } }
            steps {
                dockerECRImagePush('$imageName', '$dockerTag', 'ap-south-1')
            }
        }

        stage('Update Helm Values') {
            when { expression { !(env.BRANCH_NAME == 'master' && params.DEPLOY_TO_PROD && params.PROD_IMAGE?.trim()) } }
            steps {
                dir('helm') {
                    sh """
                        sed -i 's|__MODEL_IMAGE_REPOSITORY__|${imageName}|g' values.yaml
                        sed -i 's|__MODEL_IMAGE_TAG__|${dockerTag}|g' values.yaml
                    """
                }
            }
        }

        stage('Kubernetes Deploy - DEV') {
            when { branch 'dev' }
            steps { kubernetesEKSHelmDeploy('movie-analyzer-model', 'dev') }
        }

        stage('Kubernetes Deploy - STAGING') {
            when { branch 'staging' }
            steps { kubernetesEKSHelmDeploy('movie-analyzer-model', 'staging') }
        }

        stage('Kubernetes Deploy - PROD (Inactive Slot)') {
            when {
                allOf {
                    branch 'master'
                    expression { return params.DEPLOY_TO_PROD == true }
                }
            }
            steps {
                kubernetesEKSHelmBlueGreenDeploy('movie-analyzer-model', "${imageName}", "${params.PROD_IMAGE?.trim() ?: dockerTag}", 'prod')
            }
        }
    }
}
