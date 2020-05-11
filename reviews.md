1.`list`

_Parameters_: 

`--maxResults` - (**Optional**) by default 100

`--startIndex` - (**Optional**) by default 0

`--translationLanguage` - (**Optional**)

`--token` - (**Optional**)

Example: 

`reviews list --config service_account.json --packageName <com.my.package>`
***
2.`get`

_Parameters_: 

`--reviewId` - (**Require**) 

`--translationLanguage` - (**Optional**)

Example: 

`reviews get --config service_account.json --packageName <com.my.package> --reviewId <reviewId>`

***

3.`reply`

_Parameters_: 

`--reviewId` - (**Require**) 

`--translationLanguage` - (**Optional**)

`--replyText` - (**Require**) 

Example: 

`reviews reply --config service_account.json --packageName <com.my.package> --reviewId <reviewId> --replyText "My reply"`