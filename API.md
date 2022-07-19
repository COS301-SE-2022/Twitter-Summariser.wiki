# Endpoint prefix: 
`https://<API-ID>.execute-api.us-east-1.amazonaws.com/dev/`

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
* Type: get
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
* Type: post
* Request Body:
> apiKey <br>
* Response Body: 
> Reports[ <br/>
>> ReportID <br/>
>> title <br/>
>> author <br/>
>> dateCreated <br/>
]

## get Report
* Endpoint: prefix+getReport
* Type: post
* Request Body:
> reportID <br/>
> apiKey <br/>
* Response Body:
> permissions: 'OWNER' | 'VIEWER' | 'EDITOR'
> report: report [
>> block[ <br/>
>>> blockType <br/>
>>> position <br/>
>>> Tweet/RichText <br/>
>> ] <br/>
>> numOfBlocks <br/>
> ] <br/>

When you getReport, please make sure you check the permissions to return the correct report view, as in if the permission is "VIEWER", display the report in view mode and as well if the the report is published, always return it in view mode and only the owner should have the ability to unpublish it, i.e permission should be "OWNER". And if a report is a draft report only the "OWNER" can share it. As well only the owner can share the report for editing and only when the report is a draft(and only the owner can share a draft report". But everyone can share a report only in view mode tho.

## Publish report
* Endpoint: prefix+publishReport
* Type: post
* Request Body:
> reportID <br/>
> apiKey <br/>
* Response Body:
>


## Unpublish report
* Endpoint: prefix+unpublishReport
* Type: post
* Request Body:
> reportID <br/>
> apiKey <br/>
* Response Body:
>

## Delete Draft report
* Endpoint: prefix+deleteDraftReport
* Type: post
* Request Body:
> reportID <br/>
> apiKey <br/>
* Response Body:
> report <br/>
>> reportID <br/>
>> status <br/>
>> dateCreated <br/>
>> title <br/>
>> author <br/>

## Delete result set
* Endpoint: prefix+deleteResultSet
* Type: post
* Request Body:
> resultSetID <br/>
> apiKey <br/>
* Response Body:
> 

## Share report
* Endpoint: prefix+shareReport
* Type: post
* Request Body:
* type: (Either "EDITOR" or "VIEWER")
> reportID <br/>
> apiKey <br/>
> email <br/>
* Response Body:
> 

## get Share report
* Endpoint: prefix+getSharedReport
* Type: post
* Request Body:
> apiKey <br/>
* Response Body:
> Reports[ <br/>
>> ReportID <br/>
>> title <br/>
>> author <br/>
>> dateCreated <br/>
]

## delete report block
* Endpoint: prefix+deleteReportBlock
* Type: post
* Request Body:
> apiKey <br/>
> reportID <br/>
> reportBlockID <br/>
* Response Body:
> 

## Get All My Publish Reports
* Endpoint: prefix+getAllMyPublishedReports
* Type: post
* Request Body:
> apiKey <br>
* Response Body: 
> Reports[ <br/>
>> ReportID <br/>
>> title <br/>
>> author <br/>
>> dateCreated <br/>
]

## Get result set
* Endpoint: prefix+getResultSet
* Type: post
* Request Body:
> apiKey <br>
> resultSetID <br/>
* Response Body: 
> sortOption <br/>
> filterOption <br/>
> dateCreated <br/>
> searchPhrase <br/>
> id <br/>
> tweets [<br/>
>> tweetIDs
>]

## Add custom tweets
* Endpoint: prefix+addCustomTweet
* Type: post
* Request Body:
> apiKey <br>
> reportID <br/>
> url <br>
* Response Body: 
> 

## reorder tweets
* Endpoint: prefix+reorderTweets
* Type: post
* Request Body:
> apiKey <br>
> reportID <br/>
> reportBlockID1 <br/>
> reportBlockID2 <br/>
* Response Body: 
> 
