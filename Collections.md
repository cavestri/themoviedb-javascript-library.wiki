	theMovieDb.collections
## Methods

**getCollection(options, parameter1, parameter2)**

This method allows you to get the basic collection information for a specific collection id, it accepts three parameters, the first one must be an object that must have a collection id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: id (collection id - required), language (ISO 639-1 code) and append_to_response (Comma separated, any collection method)

Call the method:

	theMovieDb.collections.getCollection({"id": 10}, successCB, errorCB);


**getCollectionImages(options, parameter1, parameter2)**

This method allows you to get all of the images for a particular collection by collection id, it accepts three parameters, the first one must be an object that must have a collection id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: id (collection id - required), language (ISO 639-1 code), append_to_response (Comma separated, any collection method) and include_image_language (Comma separated, a valid ISO 69-1)
Call the method:

	theMovieDb.collections.getCollectionImages({"id": 10}, successCB, errorCB);
