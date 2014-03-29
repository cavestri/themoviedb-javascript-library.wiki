	theMovieDb.certifications
## Methods
**getList(parameter1, parameter2)**

This method allows you to get the list of supported certifications for movies, it accepts two parameters that must be functions and will be used as callbacks for the request.

Call the method:

	theMovieDb.certifications.getList(successCB, errorCB)

If all goes fine, the request will end calling the success callback and will return something like:

	{
		"certifications" : {
			"AU" : [{
					"certification" : "E",
					"meaning" : "Exempt from classification. Films that are exempt from classification must not contain contentious material (i.e. material that would ordinarily be rated M or higher).",
					"order" : 1
				}, {
					"certification" : "G",
					"meaning" : "General. The content is very mild in impact.",
					"order" : 2
				}
			]
		}
	}