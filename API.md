# Endpoint prefix: `https://3vdykbiva3.execute-api.us-east-1.amazonaws.com/dev/`

## Sign Up
* Endpoint: prefix+signup <br />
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
* Endpoint: prefix+/login <br/>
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
* Endpoint: prefix+searchTweets <br/>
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
* Endpoint: prefix+generateReport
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
]

## Get All Published Reports
* Endpoint: prefix+getAllPublishedReports
* Type: post
* Request Body:
* Response Body: 
> Reports[ <br/>
>> ReportID <br/>
>> title <br/>
>> author <br/>
>> dateCreated <br/>
]

## Get All My Draft Reports
* Endpoint: prefix+getAllMyDraftReports
* Type: get
* Request Body:
> apiKey <br>
* Response Body: 
> Reports[ <br/>
>> ReportID <br/>
>> title <br/>
>> author <br/>
>> dateCreated <br/>
]

## get draft Report
* Endpoint: prefix+getDraftReport
* Type: post
* Request Body:
> reportID
> apiKey
* Response Body:
> report [
>> block[ <br/>
>>> blockType <br/>
>>> position <br/>
>>> Tweet/RichText <br/>
>> ] <br/>
>> numOfBlocks <br/>
> ]

## get published Report
* Endpoint: prefix+getPublishedReport
* Type: post
* Request Body:
> reportID
* Response Body:
> report [
>> block[ <br/>
>>> blockType <br/>
>>> position <br/>
>>> Tweet/RichText <br/>
>> ] <br/>
>> numOfBlocks <br/>
> ]