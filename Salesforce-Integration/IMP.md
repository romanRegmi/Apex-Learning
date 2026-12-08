 site users cannot be owners.

  You're absolutely correct to question this! There's a **mismatch** between the comment and the actual implementation.

## The Issue

The parameter `closeCaseReason` in the method signature is **NOT** coming from the request payload (body). Let me explain how Apex REST parameters work:

### How Apex REST Parameters Work

When you define parameters in an Apex REST method like this:
```apex
@HttpPost
global static void closeCase(String closeCaseReason) {
    // ...
}
```

Apex will try to populate `closeCaseReason` from:
1. **Query parameters** (e.g., `?closeCaseReason=value`)
2. **JSON body fields** if the body is a simple JSON object with matching field names

However, this is **unreliable and not the recommended approach** for POST requests.

## The Correct Way to Handle POST Payloads

You should explicitly parse the request body:

```apex
@RestResource(urlMapping='/case/*/closeCase')
global class CaseCloseResource {
    @HttpPost
    global static void closeCase() {
        // Parse URL context
        RestRequest req = RestContext.request;
        String[] uriParts = req.requestURI.split('/');
        Id caseId = uriParts[2];
        
        // Parse the request body (payload)
        String requestBody = req.requestBody.toString();
        Map<String, Object> payload = (Map<String, Object>) JSON.deserializeUntyped(requestBody);
        String closeCaseReason = (String) payload.get('closeCaseReason');
        
        // Call the service
        CaseService.closeCases(
            new Set<Id> { caseId }, 
            closeCaseReason
        );
    }
}
```

## Client-Side Example (Python)

```python
import requests
import json

case_id = "500XXXXXXXXXXXXXXX"
url = f"{BASE_URL}/case/{case_id}/closeCase"

payload = {
    "closeCaseReason": "Customer request"
}

response = requests.post(
    url, 
    headers={"Content-Type": "application/json"},
    data=json.dumps(payload)
)
```

## Alternative: Using a Wrapper Class

For cleaner code and better type safety, you can use a wrapper class:

```apex
@RestResource(urlMapping='/case/*/closeCase')
global class CaseCloseResource {
    
    // Wrapper class for the request
    global class CloseCaseRequest {
        public String closeCaseReason;
    }
    
    @HttpPost
    global static void closeCase() {
        // Parse URL context
        RestRequest req = RestContext.request;
        String[] uriParts = req.requestURI.split('/');
        Id caseId = uriParts[2];
        
        // Deserialize request body into wrapper
        String requestBody = req.requestBody.toString();
        CloseCaseRequest requestData = (CloseCaseRequest) JSON.deserialize(
            requestBody, 
            CloseCaseRequest.class
        );
        
        // Call the service
        CaseService.closeCases(
            new Set<Id> { caseId }, 
            requestData.closeCaseReason
        );
    }
}
```

## Summary

**To answer your questions:**

1. ✅ **Yes, the payload is in `req.requestBody`** - you need to explicitly parse it
2. ❌ **The original code's approach is incorrect** - method parameters don't reliably map to POST body content
3. ✅ **Yes, this is possible in Apex** - you just need to explicitly parse the request body using `JSON.deserializeUntyped()` or `JSON.deserialize()`

The correct pattern is: **always explicitly parse `RestContext.request.requestBody`** for POST requests rather than relying on method parameters.



---

can I create an api that directly downloads a csv file when the api endpoint is hit?
Yes — set the `Content-Type` to `text/csv`, add a `Content-Disposition: attachment` header to trigger the browser download, and write CSV text into the response body instead of JSON.

```java
@HttpGet
global static void getAccountCsv() {
    String nameParam = RestContext.request.params.get('Name');

    try {
        List<Account> acc = new List<Account>();

        if (String.isBlank(nameParam)) {
            acc = [SELECT Id, Name, Type FROM Account WITH SYSTEM_MODE];
        } else {
            acc = [SELECT Id, Name, Type FROM Account WHERE Name = :nameParam WITH SYSTEM_MODE];
        }

        String csv = 'Id,Name,Type\n';
        for (Account a : acc) {
            csv += a.Id + ',' + escapeCsv(a.Name) + ',' + escapeCsv(a.Type) + '\n';
        }

        RestContext.response.addHeader('Content-Type', 'text/csv');
        RestContext.response.addHeader('Content-Disposition', 'attachment; filename="accounts.csv"');
        RestContext.response.responseBody = Blob.valueOf(csv);

    } catch (Exception e) {
        RestContext.response.statusCode = 500;
        RestContext.response.addHeader('Content-Type', 'application/json');
        RestContext.response.responseBody = Blob.valueOf('{"error":"An error occurred"}');
    }
}

private static String escapeCsv(String val) {
    if (val == null) return '';
    if (val.contains(',') || val.contains('"') || val.contains('\n')) {
        val = '"' + val.replace('"', '""') + '"';
    }
    return val;
}
```
