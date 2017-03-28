Hello, this is the main page of the **wiki**, here you will find some examples about the use of the javascript library.

Before start you will need a **valid api key** to interact with the **RESTful API** of [themoviedb.org](http://www.themoviedb.org/documentation/api "themoviedb.org RESTful API"), please go to their website and ask for one.

Once you have the api key, you can start using the library, below you will find all the available methods including the description and usage example of each of them.

If you find any error with the library or the description please fill a new bug on the [issues section](https://github.com/cavestri/themoviedb-javascript-library/issues "Add a new bug").

Library Configuration
=====================

At the top of the **themoviedb.js** file you will see something like:

    api_key: "",
    base_uri: "http://api.themoviedb.org/3/",
    images_uri: "http://image.tmdb.org/t/p/",
    timeout: 2000,

You will need update the **api_key** variable with your api key, you can do it modifying the file directly or programmatically, by example:

	theMovieDb.common.api_key = "apikey";

Currently the **RESTful API** allow the use of **SSL** conections, if you like to use that feature you will need change the **base_uri** parameter and **images_uri**, as follow:

	theMovieDb.common.base_uri = "https://api.themoviedb.org/3/";

and

	theMovieDb.common.images_uri = "https://image.tmdb.org/t/p/";

The last configuration parameter is the timeout, currently is set to 5000 milliseconds (5 seconds) but you can change it:

	theMovieDb.common.timeout = 2000

API Methods
===========


In the examples for each method i'm using two callbacks functions (one for success and one for error responses) that you could define like:

	function successCB(data) {
		console.log("Success callback: " + data);
	};
            
	function errorCB(data) {
            	console.log("Error callback: " + data);
        };

The libray matches one a one with the API described in https://developers.themoviedb.org if you find any error please submit an [add bug](https://github.com/cavestri/themoviedb-javascript-library/issues).

- [Configuration](https://github.com/cavestri/themoviedb-javascript-library/wiki/Configuration)
- [Account](https://github.com/cavestri/themoviedb-javascript-library/wiki/Account)
- [Authentication](https://github.com/cavestri/themoviedb-javascript-library/wiki/Authentication)
- [Certifications](https://github.com/cavestri/themoviedb-javascript-library/wiki/Certifications)
- [Changes](https://github.com/cavestri/themoviedb-javascript-library/wiki/Changes)
- [Collections](https://github.com/cavestri/themoviedb-javascript-library/wiki/Collections)
- [Companies](https://github.com/cavestri/themoviedb-javascript-library/wiki/Companies)
- [Credits](https://github.com/cavestri/themoviedb-javascript-library/wiki/Credits)
- [Discover](https://github.com/cavestri/themoviedb-javascript-library/wiki/Discover)
- [Find](https://github.com/cavestri/themoviedb-javascript-library/wiki/Find)
- [Genres](https://github.com/cavestri/themoviedb-javascript-library/wiki/Genres)
- [Jobs](https://github.com/cavestri/themoviedb-javascript-library/wiki/Jobs)
- [Keywords](https://github.com/cavestri/themoviedb-javascript-library/wiki/Keywords)
- [Lists](https://github.com/cavestri/themoviedb-javascript-library/wiki/Lists)
- [Movies](https://github.com/cavestri/themoviedb-javascript-library/wiki/Movies)
- [Networks](https://github.com/cavestri/themoviedb-javascript-library/wiki/Networks)
- [People](https://github.com/cavestri/themoviedb-javascript-library/wiki/People)
- [Reviews](https://github.com/cavestri/themoviedb-javascript-library/wiki/Reviews)
- [Search](https://github.com/cavestri/themoviedb-javascript-library/wiki/Search)
- [Timezones](https://github.com/cavestri/themoviedb-javascript-library/wiki/Timezones)
- [TV](https://github.com/cavestri/themoviedb-javascript-library/wiki/TV)
- [TV Seasons](https://github.com/cavestri/themoviedb-javascript-library/wiki/TV%20Seasons)
- [TV Episodes](https://github.com/cavestri/themoviedb-javascript-library/wiki/TV%20Episodes)

Status Code
===========

Check the possible returned status codes [here](https://www.themoviedb.org/documentation/api/status-codes).

API Reference
=============

Check the API latest news [here](https://www.themoviedb.org/documentation/api).