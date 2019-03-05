	apiVersion: apps/v1beta1
	kind: Deployment
	metadata:
	  name: order-service-v0-1
	spec:
	  replicas: 1
	  template:
	    metadata:
	      labels:
	        app: order-service-v0-1
	    spec:
	      containers:
	      - name: order-service-v0-1
	        image: mycompany.azurecr.io/orderservice:v0.1.8
	        resources:
	          limits:
	            memory: "512Mi"
	            cpu: "500m"
	          requests:
	            memory: "50Mi"
	            cpu: "50m"            
	        ports:
	        - containerPort: 80
	      imagePullSecrets:
	      - name: mycompany-secret-name
	---
	apiVersion: v1
	kind: Service
	metadata:
	  name: order-service-v0-1
	spec:
	  ports:
	  - protocol: TCP
	    port: 80
	    targetPort: 80
	  selector:
	    app: order-service-v0-1