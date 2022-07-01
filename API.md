# Endpoint prefix: `https://3vdykbiva3.execute-api.us-east-1.amazonaws.com/dev/`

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
* Endpoint: http://localhost:4000/dev/search <br/>
* Type: Post
* Request Body:
> apiKey <br>
> keyword <br/>
> numOfTweets <br/>
> sortBy <br/>
>> byLikes <br/>
>> byComments <br/>
>> byRetweets <br/>

> filterBy <br/>
>> noneReply <br/>
>> verifiedTweets<br/>

## Generate Report
* Endpoint: https://czbmusycz2.execute-api.us-east-1.amazonaws.com/dev/generateReport
* Type: Post
* Request Body:
> apiKey <br/>
> resultSetID <br/>
> author <br/>

* Response Body:
> Report <br/>
>> reportID <br/>
>> resultSetID <br/>
>> apiKey <br/>
>> dateCreated <br/>
>> author <br/>

> Tweets [ <br/>
>> username <br/>
>> fullname <br/>
>> dateOT <br/>
>> numComments <br/>
>> numLikes <br/>
>> numRetweets <br/>
>> text <br/>
>> tweetId <br/>
>> resultSetId <br/>
