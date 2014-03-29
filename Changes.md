	theMovieDb.changes
## Methods

**getMovieChanges(options, parameter1, parameter2)**

The **getMovieChanges** method allows you to get a list of movie that have been edited, it accepts three parameters, the first one must be an object that could be empty or have the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

**Allowed options:**

**page:** Minimum 1, maximum 1000.
**start_date:** YYYY-MM-DD
**end_date:** YYYY-MM-DD

**Example:**

Define two callbacks, one for success and another for error:

	function successCB(data) {
		console.log(data);
	};
            
	function errorCB(data) {
		console.log(data);
    };

Call the method:

	theMovieDb.changes.getMovieChanges({}, successCB, errorCB);

If all goes fine, the request will end calling the success callback and will return something like:

	{
		"results" : [{
				"id" : 11049,
				"adult" : false
			}, {
				"id" : 255420,
				"adult" : false
			}
		],
		"page" : 1,
		"total_pages" : 12,
		"total_results" : 1121
	}

**getPersonChanges(options, parameter1, parameter2)**

The **getPersonChanges** method allows you to get a list of personas that have been edited, it accepts three parameters, the first one must be an object that could be empty or have the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

**Allowed options:**

**page:** Minimum 1, maximum 1000.
**start_date:** YYYY-MM-DD
**end_date:** YYYY-MM-DD

**Example:**

Define two callbacks, one for success and another for error:

	function successCB(data) {
		console.log(data);
	};
            
	function errorCB(data) {
		console.log(data);
    };

Call the method:

	theMovieDb.changes.getMovieChanges({}, successCB, errorCB);

If all goes fine, the request will end calling the success callback and will return something like:

	{
		"results" : [{
				"id" : 1082293,
				"adult" : false
			}, {
				"id" : 1086608,
				"adult" : false
			}
		],
		"page" : 1,
		"total_pages" : 4,
		"total_results" : 311
	}
