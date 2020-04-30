1.`list`

_Parameters_: 

`--maxResults` - (**Optional**) by default 100

`--startIndex` - (**Optional**) by default 0

`--translationLanguage` - (**Optional**)

`--token` - (**Optional**)

Example: 

`reviews list --key service_account.json --packageName <com.my.package>`
***
2.`get`

_Parameters_: 

`--reviewId` - (**Require**) 

`--translationLanguage` - (**Optional**)

Example: 

`reviews get --key service_account.json --packageName <com.my.package> --reviewId <reviewId>`

***

3.`reply`

_Parameters_: 

`--reviewId` - (**Require**) 

`--translationLanguage` - (**Optional**)

`--replyText` - (**Require**) 

Example: 

`reviews reply --key service_account.json --packageName <com.my.package> --reviewId <reviewId> --replyText "My reply"`