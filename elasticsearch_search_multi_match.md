	{
	  "query": {
	    "multi_match": {
	      "query": "奶粉",
	      "fields": [
	      	"name", 
	      	"detail.content"
	      ],
	      "type": "phrase"
	    }
	  },
	  "sort": [
	    { "_ts" : "desc" }
	  ]
	}