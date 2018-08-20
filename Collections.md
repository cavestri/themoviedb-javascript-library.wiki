**getCollection(options, parameter1, parameter2)**

This method allows you to get the basic collection information for a specific collection id, it accepts three parameters, the first one must be an object that must have a collection id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/collections/get-collection-details).

Call the method:

	theMovieDb.collections.getCollection({"id": 10}, successCB, errorCB);


**getCollectionImages(options, parameter1, parameter2)**

This method allows you to get all of the images for a particular collection by collection id, it accepts three parameters, the first one must be an object that must have a collection id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](https://developers.themoviedb.org/3/collections/get-collection-images).

Call the method:

	theMovieDb.collections.getCollectionImages({"id": 10}, successCB, errorCB);
