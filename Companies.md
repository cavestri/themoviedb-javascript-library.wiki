	theMovieDb.companies
## Methods

**getCompany(options, parameter1, parameter2)**

This method allows you to get all of the basic information about a company, it accepts three parameters, the first one must be an object that must have a company id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: id (collection id - required) and append_to_response (Comma separated, any company method)

Call the method:

	theMovieDb.companies.getCompany({"id": 5}, successCB, errorCB);

If all goes fine, the request will end calling the success callback and will return something like:

	{
		"description" : "Columbia Pictures Industries, Inc. (CPII) is an American film production and distribution company. Columbia Pictures now forms part of the Columbia TriStar Motion Picture Group, owned by Sony Pictures Entertainment, a subsidiary of the Japanese conglomerate Sony. It is one of the leading film companies in the world, a member of the so-called Big Six. It was one of the so-called Little Three among the eight major film studios of Hollywood's Golden Age.",
		"headquarters" : "Culver City, California",
		"homepage" : "http://www.sonypictures.com/",
		"id" : 5,
		"logo_path" : "/mjUSfXXUhMiLAA1Zq1TfStNSoLR.png",
		"name" : "Columbia Pictures",
		"parent_company" : {
			"name" : "Sony Pictures Entertainment",
			"id" : 5752,
			"logo_path" : "/sFg00KK0vVq3oqvkCxRQWApYB83.png"
		}
	}


**getCompanyMovies(options, parameter1, parameter2)**

This method allows you to get a list of movies associated with a particular company, it accepts three parameters, the first one must be an object that must have a company id and can have one (or more) of the allowed options, the others two parameters must be functions and will be used as callbacks for the request.

The allowed options are: id (collection id - required), language (ISO 639-1 code) and append_to_response (Comma separated, any company method)

Call the method:

	theMovieDb.companies.getCompanyMovies({"id": 5}, successCB, errorCB);

If all goes fine, the request will end calling the success callback and will return something like:

	{
		"id" : 5,
		"page" : 1,
		"results" : [{
				"adult" : false,
				"backdrop_path" : "/dtfNOb332IaJlQoShW6lvyDqmRq.jpg",
				"id" : 35692,
				"original_title" : "The Black Knight",
				"release_date" : "1954-08-26",
				"poster_path" : "/fxHbWfYLqPatjgk2mZ0FLuRnQqA.jpg",
				"popularity" : 0.598,
				"title" : "The Black Knight",
				"vote_average" : 10.0,
				"vote_count" : 1
			}, {
				"adult" : false,
				"backdrop_path" : "/1Iu6grQvFpi0i86s3bxzmz0P7NM.jpg",
				"id" : 10333,
				"original_title" : "The Prince of Tides",
				"release_date" : "1991-12-25",
				"poster_path" : "/56eEFAMnlcGEdGCdVE5x6tx7B7F.jpg",
				"popularity" : 0.69,
				"title" : "The Prince of Tides",
				"vote_average" : 9.0,
				"vote_count" : 1
			}, {
				"adult" : false,
				"backdrop_path" : null,
				"id" : 43253,
				"original_title" : "The Tall T",
				"release_date" : "1957-04-02",
				"poster_path" : "/30JrfmaXwdEIJigK9uNh32uDzey.jpg",
				"popularity" : 0.23,
				"title" : "The Tall T",
				"vote_average" : 8.8,
				"vote_count" : 2
			}, {
				"adult" : false,
				"backdrop_path" : "/k9dJ6wKKg1Ye8XCGuNOtPoTpRn9.jpg",
				"id" : 24807,
				"original_title" : "Mr. Deeds Goes to Town",
				"release_date" : "1936-04-12",
				"poster_path" : "/okosFT368wlEOGnbOX8yZWDnjm.jpg",
				"popularity" : 0.437,
				"title" : "Mr. Deeds Goes to Town",
				"vote_average" : 8.8,
				"vote_count" : 5
			}, {
				"adult" : false,
				"backdrop_path" : "/bNRn6r7x3jd4XHqzyiwn6gImaKk.jpg",
				"id" : 26857,
				"original_title" : "The Tingler",
				"release_date" : "1959-07-29",
				"poster_path" : "/A57yrG2WnZb6H0ZBPYpN3EW4VMm.jpg",
				"popularity" : 0.328734308,
				"title" : "The Tingler",
				"vote_average" : 8.5,
				"vote_count" : 2
			}, {
				"adult" : false,
				"backdrop_path" : "/jgcZmS6sX56X44vdh34AJKzeR1M.jpg",
				"id" : 42700,
				"original_title" : "The Night of the Generals",
				"release_date" : "1967-01-29",
				"poster_path" : "/tD3whXEEdkgLC7jjuhP4Bg99wKH.jpg",
				"popularity" : 0.7659,
				"title" : "The Night of the Generals",
				"vote_average" : 8.5,
				"vote_count" : 4
			}, {
				"adult" : false,
				"backdrop_path" : "/8212U6Plx4bJy9q17uAEwnjSK02.jpg",
				"id" : 64533,
				"original_title" : "Bruce Springsteen and the E Street Band: Houston 78 House Cut",
				"release_date" : "1978-12-08",
				"poster_path" : "/AsrPufWD1VO1I9J4zQv6ovdqQAm.jpg",
				"popularity" : 0.23,
				"title" : "Bruce Springsteen and the E Street Band: Houston 78 House Cut",
				"vote_average" : 8.5,
				"vote_count" : 1
			}, {
				"adult" : false,
				"backdrop_path" : "/pVJUzreUKyMZ6MAsl1aLx8Jyl9w.jpg",
				"id" : 65114,
				"original_title" : "The Cockleshell Heroes",
				"release_date" : "1956-03-27",
				"poster_path" : "/hZrdzDjkExYYYMfNupC4Hz4Asqu.jpg",
				"popularity" : 0.3956,
				"title" : "The Cockleshell Heroes",
				"vote_average" : 8.5,
				"vote_count" : 1
			}, {
				"adult" : false,
				"backdrop_path" : "/oBgflT4EXfGHabOeqheOovUGiFu.jpg",
				"id" : 164558,
				"original_title" : "One Direction: This Is Us",
				"release_date" : "2013-08-30",
				"poster_path" : "/f8HCLK5RgOkSiNJ9bGvB0PAZX9j.jpg",
				"popularity" : 1.15063440838535,
				"title" : "One Direction: This Is Us",
				"vote_average" : 8.5,
				"vote_count" : 27
			}, {
				"adult" : false,
				"backdrop_path" : "/zXp2ydvhO9qGzpIsb1CWeKnn5yg.jpg",
				"id" : 654,
				"original_title" : "On the Waterfront",
				"release_date" : "1954-07-28",
				"poster_path" : "/yUInNNpBUBJmn5TgUehCEOGmZDg.jpg",
				"popularity" : 1.7780617605499,
				"title" : "On the Waterfront",
				"vote_average" : 8.4,
				"vote_count" : 23
			}, {
				"adult" : false,
				"backdrop_path" : "/8gCvDMPXqFTzMeLs4ciEHSny5Kc.jpg",
				"id" : 18118,
				"original_title" : "Mackenna's Gold",
				"release_date" : "1969-01-01",
				"poster_path" : "/wACBMORmyP94r7mRmZThIUBMdHM.jpg",
				"popularity" : 0.91882125,
				"title" : "Mackenna's Gold",
				"vote_average" : 8.3,
				"vote_count" : 3
			}, {
				"adult" : false,
				"backdrop_path" : "/oSUAezCAa2dXbkJblUqJQwcKVKK.jpg",
				"id" : 10911,
				"original_title" : "The Guns of Navarone",
				"release_date" : "1961-06-22",
				"poster_path" : "/eNOAaub9ZVFQjTbZX1UKAXRIfJv.jpg",
				"popularity" : 1.364841805484,
				"title" : "The Guns of Navarone",
				"vote_average" : 8.2,
				"vote_count" : 27
			}, {
				"adult" : false,
				"backdrop_path" : "/dwy7iMMePSfSNXvahTQPmygot1g.jpg",
				"id" : 3083,
				"original_title" : "Mr. Smith Goes to Washington",
				"release_date" : "1939-10-19",
				"poster_path" : "/5Z7WhbH9yinIcvEDtUUbbMUQHRY.jpg",
				"popularity" : 0.96324,
				"title" : "Mr. Smith Goes to Washington",
				"vote_average" : 8.1,
				"vote_count" : 14
			}, {
				"adult" : false,
				"backdrop_path" : "/AseCvbKqGUpdctLDQXcySHe64Ji.jpg",
				"id" : 21564,
				"original_title" : "Human Desire",
				"release_date" : "1954-08-05",
				"poster_path" : "/67PQyYNqc4oLyjIFEDKZdFsussb.jpg",
				"popularity" : 0.23,
				"title" : "Human Desire",
				"vote_average" : 8.0,
				"vote_count" : 1
			}, {
				"adult" : false,
				"backdrop_path" : "/4obt4AR0GTv3UHirv0gsn26KdgB.jpg",
				"id" : 43199,
				"original_title" : "The Eddy Duchin Story",
				"release_date" : "1956-06-21",
				"poster_path" : "/k5Ps1sAPZzTE8CUYu7h8I6q4WFN.jpg",
				"popularity" : 0.345,
				"title" : "The Eddy Duchin Story",
				"vote_average" : 8.0,
				"vote_count" : 2
			}, {
				"adult" : false,
				"backdrop_path" : "/4JTEWV2NkTlHpbpcdXhSVxj9ATo.jpg",
				"id" : 25560,
				"original_title" : "The Taming of the Shrew",
				"release_date" : "1967-03-07",
				"poster_path" : "/uI396OS1mORdEIjgzS446utOWqL.jpg",
				"popularity" : 0.344336312,
				"title" : "The Taming of the Shrew",
				"vote_average" : 8.0,
				"vote_count" : 2
			}, {
				"adult" : false,
				"backdrop_path" : "/yAoGk08fNA9mkChEcELCGspZQUg.jpg",
				"id" : 25728,
				"original_title" : "The Mob",
				"release_date" : "1951-09-07",
				"poster_path" : "/5YunWdhikBkadxaNJ9UZS2CplYR.jpg",
				"popularity" : 0.368,
				"title" : "The Mob",
				"vote_average" : 8.0,
				"vote_count" : 1
			}, {
				"adult" : false,
				"backdrop_path" : "/j7sKT274A4zJ5k1jGqtKJPFA6h0.jpg",
				"id" : 31650,
				"original_title" : "Someone to Watch Over Me",
				"release_date" : "1987-10-09",
				"poster_path" : "/dQrYvau9NLJyDyVLhJn5WhpnqBR.jpg",
				"popularity" : 0.344814275,
				"title" : "Someone to Watch Over Me",
				"vote_average" : 8.0,
				"vote_count" : 2
			}, {
				"adult" : false,
				"backdrop_path" : "/w2GoONlwGRuf4Z5aQhvruVmlcSs.jpg",
				"id" : 34106,
				"original_title" : "You Can't Take It with You",
				"release_date" : "1938-08-23",
				"poster_path" : "/8ka9urAjeIiQrsPZgoL9mbsIc0h.jpg",
				"popularity" : 0.437,
				"title" : "You Can't Take It with You",
				"vote_average" : 8.0,
				"vote_count" : 8
			}, {
				"adult" : false,
				"backdrop_path" : "/qWRtM5v44yfuX1foHZPGhYbQEjx.jpg",
				"id" : 3085,
				"original_title" : "His Girl Friday",
				"release_date" : "1940-01-11",
				"poster_path" : "/5RPOMMvuAmIXkzKOqCJPbhcSOHL.jpg",
				"popularity" : 0.79432326774375,
				"title" : "His Girl Friday",
				"vote_average" : 7.9,
				"vote_count" : 7
			}
		],
		"total_pages" : 16,
		"total_results" : 317
	}

