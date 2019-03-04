        #!/bin/bash -xe

        # Variables
        NAME=commonnginx
        MAJOR=0
        MINOR=1

        # Please do not modify the followings
        USERNAME=yourusername
        PASSWORD=yourpassword
        COMPANY=yourcompany
        HOST=${COMPANY}.azurecr.io
        IMAGE=${NAME}service:v${MAJOR}.${MINOR}.${BUILD_NUMBER}
        cd ./src
        pwd
        cd ./${NAME^}Service
        # Build service by using Dockerfile with tag latest
        docker build . --tag ${HOST}/${IMAGE} --file Dockerfile --rm=false
        # Docker login to ${HOST} with username & password
        docker login ${HOST} -u $USERNAME -p $PASSWORD
        # Push image
        docker push ${HOST}/${IMAGE}
        # Connect to the cluster on AKS 
        # az aks get-credentials --resource-group aks --name ${HOST}-aks
        # Deploy this version onto Kubernetes of Azure
        kubectl set image deployment/${NAME}-service-v${MAJOR}-${MINOR} ${NAME}-service-v${MAJOR}-${MINOR}=${HOST}/${IMAGE}
        # Remove images
        docker rmi ${HOST}/${IMAGE}