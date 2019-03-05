	#!/bin/bash

	cd /etc/nginx

	curl -O https://yourcompany.oss-us-west-1.aliyuncs.com/nginx.conf

	cat nginx.conf

	# /etc/init.d/nginx -g 'daemon off;'
	/etc/init.d/nginx start -g 'daemon off;'

	tail -f /var/log/nginx/error.log
