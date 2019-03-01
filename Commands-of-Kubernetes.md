* ###  Opening a shell on a pod

`kubectl exec -it commonnginx-service-v0-1-6858b66b8c-z8rp8 -- /bin/bash`

* ### Copying nginx.conf on Jenkins onto the pod of K8s

`kubectl cp /var/lib/jenkins/jobs/${JOB_NAME}/workspace/src/CommonnginxService/nginx.conf default/$commonnginx_pod:/etc/nginx/;`