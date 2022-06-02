## Sign Up
* Endpoint: http://localhost:3000/dev/signup <br />
* Type: Post <br/>
* Request Body: 
> email <br/>
> username <br/>
> password <br/>
> dateOfBirth <br/>
* Response Body:
> apiKey <br/>
> email <br/>
> username <br/>

## Login
* Endpoint: http://localhost:3000/dev/login <br/>
* Type: Post <br/>
* Request Body:
> email <br/>
> password <br/>
* Response Body:
> apiKey <br/>
> email <br/>
> username <br/>
* Invalid password or nonexistent email (more meaningful error responses coming):
> statusCode: 403

## Search
* Endpoint: http://localhost:3000/dev/search <br/>
* Type: Post
* Request Body:
> keyword <br/>
> numOfTweets <br/>
> sortBy <br>
    > byLikes <br>
    > byComments <br>
    > byRetweets <br>