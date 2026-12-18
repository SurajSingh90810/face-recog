node {
    def appDir = "/var/www/face-app"

    stage("Clean Workspace") {
        echo "Cleaning Jenkins Workspace"
        deleteDir()
    }

    stage("Clone Repo") {
        echo "Cloning the repo"
        git(
            branch: "main",
            url: "https://github.com/SurajSingh90810/face-recog.git"
        )
    }

    stage("Deploy to EC2") {
        echo "Deploying to EC2"
        sh """
            sudo mkdir -p ${appDir}
            sudo chown -R jenkins:jenkins ${appDir}

            rsync -av --delete --exclude='.git' --exclude='node_modules' ./ ${appDir}/

            cd ${appDir}
            npm install
            npm run build
            sudo fuser -k 3000/tcp || true
            JENKINS_NODE_COOKIE=dontKillMe nohup npm run start > app.log 2>&1 &
        """
    }
}