	theMovieDb.collections
## Methods

**getCollection(options, parameter1, parameter2)**

This method allows you to get the basic collection information for a specific collection id, it accepts three parameters, the first one must be an object that must have a collection id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: id (collection id - required), language (ISO 639-1 code) and append_to_response (Comma separated, any collection method)

Call the method:

	theMovieDb.collections.getCollection({"id": 10}, successCB, errorCB);

If all goes fine, the request will end calling the success callback and will return something like:

	{
		"id" : 10,
		"name" : "Star Wars Collection",
		"overview" : "An epic space opera theatrical film series created by George Lucas.\r The first film in the franchise was originally released on May 25, 1977, by 20th Century Fox, and became a worldwide pop culture  phenomenon, followed by two sequels, released at three-year intervals. Sixteen years after the release of the trilogy's final film, the first in a new prequel trilogy of films was released, again released at three-year intervals, with the final film released on May 19, 2005.",
		"poster_path" : "/ghd5zOQnDaDW1mxO7R5fXXpZMu.jpg",
		"backdrop_path" : "/qCECROwx3TRUEgoZv2Mz2D723QC.jpg",
		"parts" : [{
				"title" : "Star Wars: Episode IV - A New Hope",
				"id" : 11,
				"release_date" : "1977-05-25",
				"poster_path" : "/tvSlBzAdRE29bZe5yYWrJ2ds137.jpg",
				"backdrop_path" : "/4iJfYYoQzZcONB9hNzg0J0wWyPH.jpg"
			}, {
				"title" : "Star Wars: Episode V - The Empire Strikes Back",
				"id" : 1891,
				"release_date" : "1980-05-21",
				"poster_path" : "/6u1fYtxG5eqjhtCPDx04pJphQRW.jpg",
				"backdrop_path" : "/AkE7LQs2hPMG5tpWYcum847Knre.jpg"
			}, {
				"title" : "Star Wars: Episode VI - Return of the Jedi",
				"id" : 1892,
				"release_date" : "1983-05-25",
				"poster_path" : "/jx5p0aHlbPXqe3AH9G15NvmWaqQ.jpg",
				"backdrop_path" : "/bvJOpyHYWACDusvQvXxKEHFNjce.jpg"
			}, {
				"title" : "Star Wars: Episode I - The Phantom Menace",
				"id" : 1893,
				"release_date" : "1999-05-19",
				"poster_path" : "/n8V09dDc02KsSN6Q4hC2BX6hN8X.jpg",
				"backdrop_path" : "/rtG5TRrQXf11jlO9WqcYTq46jKa.jpg"
			}, {
				"title" : "Star Wars: Episode II - Attack of the Clones",
				"id" : 1894,
				"release_date" : "2002-05-16",
				"poster_path" : "/2vcNFtrZXNwIcBgH5e2xXCmVR8t.jpg",
				"backdrop_path" : "/560F7BPaxRy8BsOfVU6cW4ivM46.jpg"
			}, {
				"title" : "Star Wars: Episode III - Revenge of the Sith",
				"id" : 1895,
				"release_date" : "2005-05-19",
				"poster_path" : "/tgr5Pdy7ehZYBqBkN2K7Q02xgOb.jpg",
				"backdrop_path" : "/wUYTfFbfPiZC6Lcyt1nonr69ZmK.jpg"
			}, {
				"title" : "Star Wars: Episode VII",
				"id" : 140607,
				"release_date" : "2015-12-18",
				"poster_path" : "/rJ5TKeav6JnlO4TUzcx2KIdSHa2.jpg",
				"backdrop_path" : null
			}, {
				"title" : "Star Wars: Episode VIII",
				"id" : 181808,
				"release_date" : "2017-01-01",
				"poster_path" : null,
				"backdrop_path" : null
			}, {
				"title" : "Star Wars: Episode IX",
				"id" : 181812,
				"release_date" : "2019-12-31",
				"poster_path" : null,
				"backdrop_path" : null
			}
		]
	}



**getCollectionImages(options, parameter1, parameter2)**

This method allows you to get all of the images for a particular collection by collection id, it accepts three parameters, the first one must be an object that must have a collection id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: id (collection id - required), language (ISO 639-1 code), append_to_response (Comma separated, any collection method) and include_image_language (Comma separated, a valid ISO 69-1)
Call the method:

	theMovieDb.collections.getCollectionImages({"id": 10}, successCB, errorCB);

If all goes fine, the request will end calling the success callback and will return something like:

	{
		"id" : 10,
		"backdrops" : [{
				"aspect_ratio" : 1.78,
				"file_path" : "/qCECROwx3TRUEgoZv2Mz2D723QC.jpg",
				"height" : 720,
				"iso_639_1" : "xx",
				"vote_average" : 5.38461538461539,
				"vote_count" : 2,
				"width" : 1280
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/trf3Hi3tPOJARsCBoVMDBlpjPC4.jpg",
				"height" : 1080,
				"iso_639_1" : "en",
				"vote_average" : 5.31746031746032,
				"vote_count" : 3,
				"width" : 1920
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/d8duYyyC9J5T825Hg7grmaabfxQ.jpg",
				"height" : 1080,
				"iso_639_1" : null,
				"vote_average" : 5.31512605042017,
				"vote_count" : 5,
				"width" : 1920
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/sGxcMvC6mfCzEir0c1tldsPhZEF.jpg",
				"height" : 1080,
				"iso_639_1" : "xx",
				"vote_average" : 5.3125,
				"vote_count" : 1,
				"width" : 1920
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/n9NcXAZIurCo9RHvMahOCT244rF.jpg",
				"height" : 1080,
				"iso_639_1" : "en",
				"vote_average" : 5.3125,
				"vote_count" : 1,
				"width" : 1920
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/rgjAb1oUCzJk1U2WhtQt7gGu84U.jpg",
				"height" : 1080,
				"iso_639_1" : null,
				"vote_average" : 5.29330572808834,
				"vote_count" : 6,
				"width" : 1920
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/noKFlPn2GjuUounuxtmPnkRlZpa.jpg",
				"height" : 1080,
				"iso_639_1" : "en",
				"vote_average" : 5.25230987917555,
				"vote_count" : 4,
				"width" : 1920
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/3XwvVWP33yWOqwVlJCSZWC1Uy58.jpg",
				"height" : 720,
				"iso_639_1" : null,
				"vote_average" : 5.24509803921569,
				"vote_count" : 5,
				"width" : 1280
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/h3JDR9iruHqwGC4Dm8UbYkY9paK.jpg",
				"height" : 1080,
				"iso_639_1" : "en",
				"vote_average" : 5.23809523809524,
				"vote_count" : 2,
				"width" : 1920
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/8JLnshhK3pRzIup79skBpDGeGTC.jpg",
				"height" : 1080,
				"iso_639_1" : null,
				"vote_average" : 5.21677327647477,
				"vote_count" : 4,
				"width" : 1920
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/oGf9FeB8coLGYVp3SMHjAR809Lv.jpg",
				"height" : 1080,
				"iso_639_1" : "en",
				"vote_average" : 5.07275132275132,
				"vote_count" : 9,
				"width" : 1920
			}, {
				"aspect_ratio" : 1.78,
				"file_path" : "/qVPChlozQ1BP3svfHjiAdNneMGA.jpg",
				"height" : 1080,
				"iso_639_1" : null,
				"vote_average" : 0.0,
				"vote_count" : 0,
				"width" : 1920
			}
		],
		"posters" : [{
				"aspect_ratio" : 0.67,
				"file_path" : "/ghd5zOQnDaDW1mxO7R5fXXpZMu.jpg",
				"height" : 1500,
				"id" : "4fc6877919c295562b000042",
				"iso_639_1" : "en",
				"vote_average" : 5.56190476190476,
				"vote_count" : 12,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/mEpQbsUSekbQRdffXMeQWjeHb34.jpg",
				"height" : 1500,
				"id" : "501073a819c29505d70000b1",
				"iso_639_1" : "en",
				"vote_average" : 5.52795031055901,
				"vote_count" : 6,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/gq5Wi7i4SF3lo4HHkJasDV95xI9.jpg",
				"height" : 1500,
				"id" : "5010ab3219c295072e0005f5",
				"iso_639_1" : "en",
				"vote_average" : 5.50034506556246,
				"vote_count" : 6,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/y6oGacKFP025f0PVwG94X60jjQS.jpg",
				"height" : 1500,
				"id" : "4ea5c39834f8633bdc000027",
				"iso_639_1" : "en",
				"vote_average" : 5.45988258317025,
				"vote_count" : 10,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/aLDdG5e3c2qNMcWzlxAnW15okOr.jpg",
				"height" : 1500,
				"id" : "5010ab4c19c295062d000616",
				"iso_639_1" : "en",
				"vote_average" : 5.33759772565743,
				"vote_count" : 4,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/mfTCpTeQ3eEj2xf0SFjg7btqBDD.jpg",
				"height" : 1500,
				"id" : "5307e5c5925141111a000c0b",
				"iso_639_1" : "fr",
				"vote_average" : 5.3125,
				"vote_count" : 1,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.68,
				"file_path" : "/jVTIJ33eGKja0SfI40ntASPBmnw.jpg",
				"height" : 1240,
				"id" : "51bc2a0f760ee32150198030",
				"iso_639_1" : "fr",
				"vote_average" : 5.28860028860029,
				"vote_count" : 3,
				"width" : 844
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/zwFQlQZYf6Zh6FncP76okjFZZfh.jpg",
				"height" : 1500,
				"id" : "52f42ea9925141415f00fbd8",
				"iso_639_1" : "es",
				"vote_average" : 5.26785714285714,
				"vote_count" : 1,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/7TOaabZ4TFqtn8cD1Jw1G7ycgSs.jpg",
				"height" : 1500,
				"id" : "50c7bcd619c2957e63000172",
				"iso_639_1" : "it",
				"vote_average" : 5.26785714285714,
				"vote_count" : 1,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.71,
				"file_path" : "/me843ySolO7vwJqQcJ6OUbcRM3H.jpg",
				"height" : 1437,
				"id" : "500e29d7760ee30b9d00802b",
				"iso_639_1" : "ru",
				"vote_average" : 5.24542124542125,
				"vote_count" : 2,
				"width" : 1027
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/ilNSTtnUMe2ddDlP13d8jD0aEMN.jpg",
				"height" : 1500,
				"id" : "52c19a0e19c29558ac002df9",
				"iso_639_1" : "en",
				"vote_average" : 5.24542124542125,
				"vote_count" : 2,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.7,
				"file_path" : "/4B4OwAiu0xhOLI0p1AWBifG3qPE.jpg",
				"height" : 1426,
				"id" : "52d842a2760ee30be8039fab",
				"iso_639_1" : "fr",
				"vote_average" : 5.24542124542125,
				"vote_count" : 2,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/klv4rvIxnyJcZAI3DFvW5gHTSpM.jpg",
				"height" : 1500,
				"id" : "4f1da828760ee333730005d1",
				"iso_639_1" : "en",
				"vote_average" : 5.17687074829932,
				"vote_count" : 7,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.7,
				"file_path" : "/ui6EhLps52ZzINfrpJUj3VbO8k1.jpg",
				"height" : 2185,
				"id" : "4ff40596760ee3263a00708c",
				"iso_639_1" : "en",
				"vote_average" : 5.17216117216117,
				"vote_count" : 2,
				"width" : 1528
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/5UH606AITCZt5Q0l6ovLyD3zsif.jpg",
				"height" : 1500,
				"id" : "4ff96f8419c295058c002e91",
				"iso_639_1" : "hu",
				"vote_average" : 5.17113095238095,
				"vote_count" : 1,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.65,
				"file_path" : "/9nW1f6FqC87aNaRcNGL4J2exLkY.jpg",
				"height" : 2301,
				"id" : "515d96fa760ee34e36096f53",
				"iso_639_1" : "en",
				"vote_average" : 5.16369047619048,
				"vote_count" : 1,
				"width" : 1500
			}, {
				"aspect_ratio" : 0.75,
				"file_path" : "/mWAfAZVaw9mOOFEpaPwJHRENPza.jpg",
				"height" : 1200,
				"id" : "4ea5c39734f8633bdc000025",
				"iso_639_1" : "fr",
				"vote_average" : 5.06122448979592,
				"vote_count" : 7,
				"width" : 900
			}, {
				"aspect_ratio" : 0.67,
				"file_path" : "/ssxXzbpxQtaa20qcl3Z2vHEKwmm.jpg",
				"height" : 1500,
				"id" : "4f836e7d760ee33c31002117",
				"iso_639_1" : "en",
				"vote_average" : 5.05772005772006,
				"vote_count" : 3,
				"width" : 1000
			}, {
				"aspect_ratio" : 0.7,
				"file_path" : "/fdmSovGcTO4qeYH4llwqDsYi5cB.jpg",
				"height" : 713,
				"id" : "4ea5c38f34f8633bdc00001b",
				"iso_639_1" : "en",
				"vote_average" : 5.03105590062112,
				"vote_count" : 6,
				"width" : 500
			}
		]
	}
