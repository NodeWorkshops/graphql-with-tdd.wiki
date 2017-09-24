Our next challenge is to use a REST endpoint from within the GrpahQL server. In other words, we will create a GrpahQL endpoint that uses data from a REST server. We will be using a API called An API of Ice And Fire. An API of Ice And Fire is a REST service that returns data from the fictional world of Game of Thrones.  

GoT Trivia: Technically the first book is called 'Game of Thrones', while the entire series is called 'A Song of Ice and Fire'.

We are specifically interested in fetching information about the book. Place the following url in your browser, or do a GET in postman to see the response

```
https://anapioficeandfire.com/api/books
```

Response 

```
[
	{
		"url": "https://anapioficeandfire.com/api/books/1",
		"name": "A Game of Thrones",
		"isbn": "978-0553103540",
		"authors": [
			"George R. R. Martin"
		],
		"numberOfPages": 694,
		"publisher": "Bantam Books",
		"country": "United States",
		"mediaType": "Hardcover",
		"released": "1996-08-01T00:00:00",
		"characters": [
			"https://anapioficeandfire.com/api/characters/2",
			"https://anapioficeandfire.com/api/characters/12",
...
...
...

```

Next we will implement a query that will allow clients to request this information via our GrpahQL server.
