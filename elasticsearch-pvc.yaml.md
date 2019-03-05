	apiVersion: v1
	kind: PersistentVolumeClaim
	metadata:
	  name: elasticsearch-azurefile
	spec:
	  accessModes:
	    - ReadWriteMany
	  storageClassName: elasticsearch-azurefile
	  resources:
	    requests:
	      storage: 5Gi