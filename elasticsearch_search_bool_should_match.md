	{
	  "query": {
	    "bool": {
	      "must": [
	        {
	          "match_phrase": {
	            "name": "德国"
	          }
	        },
	        {
	          "match_phrase": {
	            "detail.content": "怀孕"
	          }
	        }
	      ]
	    }
	  },
	  "sort": [
	    { "_ts" : "desc" }
	  ]
	}