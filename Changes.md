	theMovieDb.changes
## Methods
**getMovieChanges(options, parameter1, parameter2)**

The **getMovieChanges** method allows you to get a list of movie ids that have been edited, it accept three parameters, the first one must be an object that could be empty or have the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

**Allowed options:**

**page:** Minimum 1, maximum 1000.
**start_date:** YYYY-MM-DD
**end_date:** YYYY-MM-DD

Please take in count that by default the method will return the last 24 hours and only 100 items per page. The maximum number of days that can be returned in a single request is 14. You can then use the movie changes API to get the actual data that has been changed.

Please note that the change log system to support this was changed on October 5, 2012 and will only show movies that have been edited since.

**Example:**

Define two callbacks, one for success and another for error:

	function successCB(data) {
		console.log("Success callback: " + data);
	};
            
	function errorCB(data) {
    	console.log("Error callback: " + data);
    };

Call the method to get the current configuration details:

	theMovieDb.changes.getMovieChanges({}, successCB, errorCB);

If all goes fine, the request will end calling the success callback and will return something like:

	{
		"results" : [{
				"id" : 11049,
				"adult" : false
			}, {
				"id" : 255420,
				"adult" : false
			}, {
				"id" : 64807,
				"adult" : false
			}, {
				"id" : 1548,
				"adult" : false
			}, {
				"id" : 251898,
				"adult" : false
			}, {
				"id" : 236112,
				"adult" : false
			}, {
				"id" : 963,
				"adult" : false
			}, {
				"id" : 20811,
				"adult" : false
			}, {
				"id" : 141301,
				"adult" : false
			}, {
				"id" : 207172,
				"adult" : false
			}, {
				"id" : 260588,
				"adult" : null
			}, {
				"id" : 106927,
				"adult" : false
			}, {
				"id" : 95043,
				"adult" : false
			}, {
				"id" : 1885,
				"adult" : false
			}, {
				"id" : 260644,
				"adult" : false
			}, {
				"id" : 50321,
				"adult" : false
			}, {
				"id" : 226799,
				"adult" : false
			}, {
				"id" : 258216,
				"adult" : false
			}, {
				"id" : 246221,
				"adult" : false
			}, {
				"id" : 108521,
				"adult" : false
			}, {
				"id" : 4927,
				"adult" : false
			}, {
				"id" : 201993,
				"adult" : false
			}, {
				"id" : 260594,
				"adult" : false
			}, {
				"id" : 239446,
				"adult" : false
			}, {
				"id" : 31933,
				"adult" : false
			}, {
				"id" : 206187,
				"adult" : false
			}, {
				"id" : 10714,
				"adult" : false
			}, {
				"id" : 86913,
				"adult" : false
			}, {
				"id" : 15213,
				"adult" : false
			}, {
				"id" : 234805,
				"adult" : false
			}, {
				"id" : 34466,
				"adult" : false
			}, {
				"id" : 33717,
				"adult" : false
			}, {
				"id" : 137886,
				"adult" : false
			}, {
				"id" : 28358,
				"adult" : false
			}, {
				"id" : 10865,
				"adult" : false
			}, {
				"id" : 239948,
				"adult" : false
			}, {
				"id" : 247919,
				"adult" : false
			}, {
				"id" : 1364,
				"adult" : false
			}, {
				"id" : 77505,
				"adult" : false
			}, {
				"id" : 10610,
				"adult" : false
			}, {
				"id" : 6639,
				"adult" : false
			}, {
				"id" : 8346,
				"adult" : false
			}, {
				"id" : 234760,
				"adult" : false
			}, {
				"id" : 1726,
				"adult" : false
			}, {
				"id" : 260645,
				"adult" : false
			}, {
				"id" : 260646,
				"adult" : false
			}, {
				"id" : 245466,
				"adult" : false
			}, {
				"id" : 348,
				"adult" : false
			}, {
				"id" : 2144,
				"adult" : false
			}, {
				"id" : 9613,
				"adult" : false
			}, {
				"id" : 9503,
				"adult" : false
			}, {
				"id" : 8914,
				"adult" : false
			}, {
				"id" : 2140,
				"adult" : false
			}, {
				"id" : 2018,
				"adult" : false
			}, {
				"id" : 10391,
				"adult" : false
			}, {
				"id" : 13162,
				"adult" : false
			}, {
				"id" : 122479,
				"adult" : false
			}, {
				"id" : 38935,
				"adult" : false
			}, {
				"id" : 18162,
				"adult" : false
			}, {
				"id" : 165269,
				"adult" : false
			}, {
				"id" : 259910,
				"adult" : false
			}, {
				"id" : 260647,
				"adult" : false
			}, {
				"id" : 13079,
				"adult" : false
			}, {
				"id" : 97664,
				"adult" : false
			}, {
				"id" : 24613,
				"adult" : false
			}, {
				"id" : 260648,
				"adult" : false
			}, {
				"id" : 260649,
				"adult" : false
			}, {
				"id" : 237075,
				"adult" : false
			}, {
				"id" : 260650,
				"adult" : false
			}, {
				"id" : 236639,
				"adult" : false
			}, {
				"id" : 260651,
				"adult" : false
			}, {
				"id" : 260652,
				"adult" : false
			}, {
				"id" : 195868,
				"adult" : false
			}, {
				"id" : 217085,
				"adult" : false
			}, {
				"id" : 12521,
				"adult" : false
			}, {
				"id" : 145364,
				"adult" : false
			}, {
				"id" : 260653,
				"adult" : false
			}, {
				"id" : 236470,
				"adult" : false
			}, {
				"id" : 184219,
				"adult" : false
			}, {
				"id" : 260654,
				"adult" : false
			}, {
				"id" : 260655,
				"adult" : false
			}, {
				"id" : 43333,
				"adult" : false
			}, {
				"id" : 53998,
				"adult" : false
			}, {
				"id" : 260656,
				"adult" : false
			}, {
				"id" : 260657,
				"adult" : false
			}, {
				"id" : 260658,
				"adult" : false
			}, {
				"id" : 90118,
				"adult" : false
			}, {
				"id" : 260659,
				"adult" : false
			}, {
				"id" : 82887,
				"adult" : false
			}, {
				"id" : 57008,
				"adult" : false
			}, {
				"id" : 260660,
				"adult" : false
			}, {
				"id" : 260661,
				"adult" : false
			}, {
				"id" : 25678,
				"adult" : false
			}, {
				"id" : 149414,
				"adult" : false
			}, {
				"id" : 128564,
				"adult" : false
			}, {
				"id" : 236998,
				"adult" : false
			}, {
				"id" : 180546,
				"adult" : false
			}, {
				"id" : 236996,
				"adult" : false
			}, {
				"id" : 193311,
				"adult" : false
			}, {
				"id" : 237002,
				"adult" : false
			}
		],
		"page" : 1,
		"total_pages" : 12,
		"total_results" : 1121
	}