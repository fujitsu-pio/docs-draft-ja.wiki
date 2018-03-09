## Send data as query string  
With jQuery when we send an object, it automatically converted to query string.  
Therefore the Engine Script side usually parse the body as query string (_p.util.queryParse).  

        var myObject = {
            "name": "John",
            "age": 18
        };

        $.ajax({
            type:"POST",
            url: 'https://pds-dev.areas-yui.com/sys-sbf/__/TestEngine/query_parse', // unitService engine URL (where this service is deployed)
            data: myObject, // jQuery internally convert object to query string
            headers: {
                'Accept':'application/json'
            }
        });

## Send data as JSON string  
However, if we want to send JSON and parse as JSON on the Engine Script side (JSON.parse), we must explicitly configure the request.  

        var myObject = {
            "name": "John",
            "age": 18
        };

        $.ajax({
            type:"POST",
            url: 'https://pds-dev.areas-yui.com/sys-sbf/__/TestEngine/json_parse', // unitService engine URL (where this service is deployed)
            data: JSON.stringify(myObject), // caller must explicitly convert object to JSON string
            processData: false,
            contentType: "application/json; charset=UTF-8", // inform the Engine Script that we are sending JSON
            headers: {
                'Accept':'application/json'
            }
        });
