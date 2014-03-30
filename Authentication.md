Please take a look to the [session management site](https://www.themoviedb.org/documentation/api/sessions) before use any of this methods.

**generateToken(parameter1, parameter2)**

This method allows you to generate a valid request token for user based authentication (A request token is required in order to request a session id), it accepts two parametersthat must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvepisodes).

Call the method:

	theMovieDb.authentication.generateToken(successCB, errorCB)

**validateUser(options, parameter1, parameter2)**

This method allows you to authenticate a user with a TMDb username and password, it accepts three parameters, the first one must be an object that must have a toke, username and password, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvepisodes).

Call the method:

	theMovieDb.authentication.validateUser({"request_token": <token>, "username": <username>, "password": <password>}, successCB, errorCB)

**generateSession(options, parameter1, parameter2)**

This method allows you to generate a session id for user based authentication (A session id is required in order to use any of the write methods), it accepts three parameters, the first one must be an object that must have a token, the others two parameters must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvepisodes).

Call the method:

	theMovieDb.authentication.generateSession({"request_token": <token>}, successCB, errorCB)

**generateGuestSession(options, parameter1, parameter2)**

This method allows you to generate a guest session id, it accepts two parameters that must be functions and will be used as callbacks for the request.

See the allowed options [here](http://docs.themoviedb.apiary.io/#tvepisodes).

Call the method:

	theMovieDb.authentication.generateGuestSession(successCB, errorCB)