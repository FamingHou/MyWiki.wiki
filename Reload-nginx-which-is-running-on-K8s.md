	#!/bin/bash -xe

	echo ${JOB_NAME}

	commonnginx_pod=$(kubectl get pods |grep commonnginx | awk -F ' ' '{ print $1 }')

	if [[ $commonnginx_pod ]]; then 
	    kubectl cp /var/lib/jenkins/jobs/${JOB_NAME}/workspace/src/CommonnginxService/nginx.conf default/$commonnginx_pod:/etc/nginx/; 
	    kubectl exec $commonnginx_pod -it -- /etc/init.d/nginx configtest
	    kubectl exec $commonnginx_pod -it -- /etc/init.d/nginx reload
	else 
	    echo "No commonnginx pod!"; 
	fi