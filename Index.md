# Welcome to the urlscan-api wiki!

-----

### Example Implementations:
- [To submit domain and output results when scan is complete](#submit-and-get-result)



###### Submit and get results
```
const urlscan = require('urlscan-api')

// Submits a domain and then queries to get the result of the scan when it is complete.
const APIKEY = your_api_key_here
let domaintosubmit = 'https://mycrypto.com'
new urlscan().submit(APIKEY, domaintosubmit).then( function( submitoutput ) {
    get_result(submitoutput.uuid)
} )

// console.logs the output JSON from urlscan.result( uuid)
get_result = (uuid) => {
    var resultwait = setInterval(function() {
        new urlscan().result(uuid).then( function( resultoutput ) {
            if (resultoutput.statusCode != 404) {
                console.log(JSON.stringify(resultoutput, null, 2))
                clearInterval(resultwait)
            }
        } )
    }, 10 * 1000) // re-check every 10 second
};

```