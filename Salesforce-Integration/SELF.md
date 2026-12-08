When designing APIs using apex, when do we user return statement and when do we return it as a response?

Using Direct return Statement

Use a direct return when:
You only need to return data (success cases)
You're okay with default HTTP status codes (200 for success)
The method signature specifies a concrete return type

```apex
@RestResource(urlMapping='/api/accounts/*')
global class AccountAPI {
    @HttpGet
    global static Account getAccount() {
        // Direct return - Salesforce handles serialization
        return [SELECT Id, Name FROM Account LIMIT 1];
    }

    
}

@HttpPost
global static Account createAccount(String name) {
    Account acc = new Account(Name = name);
    insert acc;
    return acc;  // Salesforce auto-serializes and returns 200
}


```

Using RestResponse Object

Use RestContext.response when:

You need to set custom HTTP status codes
You want to add custom headers
You need fine-grained control over the response
You're handling errors and want to return appropriate status codes
The method returns void

```apex
@HttpGet
global static void getAccount() {
    RestResponse res = RestContext.response;
    Account acc = [SELECT Id, Name FROM Account LIMIT 1];
    res.statusCode = 200;
    res.responseBody = Blob.valueOf(JSON.serialize(acc));
}


@RestResource(urlMapping='/api/accounts/*')
global class AccountAPI {
    @HttpPost
    global static void createAccount(String name) {
        RestResponse res = RestContext.response;
        try {
            Account acc = new Account(Name = name);
            insert acc;
            res.statusCode = 201;
            res.responseBody = Blob.valueOf(JSON.serialize(acc));
        } catch (Exception e) {
            res.statusCode = 400;
            res.responseBody = Blob.valueOf(JSON.serialize(
                new Map<String, String>{'error' => e.getMessage()}
            ));
        }
    }
}

```


Salesforce's REST API framework has specific requirements for what can be directly returned from @HttpPost (and other HTTP methods).

What CAN be returned directly:
Primitive types: String, Integer, Boolean, etc.
Standard Salesforce objects: Account, Contact, etc. (sObjects)
Lists of primitives or sObjects: List<Account>, List<String>
Simple wrapper classes that contain ONLY:
Primitives
sObjects
Other serializable types
Properties marked as global or public
What CANNOT be returned directly:
Complex nested custom classes (like your SubrequestResult)
Classes containing Map<String, Object> ← This is your issue!
Classes with Object type properties (dynamic typing)
```apex
global class SubrequestResult {
    global String referenceId;
    global Integer httpStatusCode;
    global Map<String, Object> body;  // ← THIS is the problem!
    global List<String> errors;
}
```

The Solution: Manual Serialization

This is exactly why you're using RestContext.response - it allows you to manually serialize complex objects:

```apex
@HttpPost
global static void createRecords() {  // void return type
    RestResponse res = RestContext.response;
    CompositeResponse compResp = new CompositeResponse();
    
    // Build your complex response...
    
    // Manual serialization handles Map<String, Object> just fine
    res.responseBody = Blob.valueOf(JSON.serialize(compResp));
    res.statusCode = 200;
}
```
Approach	Works With	Reason
Direct return	Simple types, sObjects, strongly-typed collections	Salesforce auto-serializer is limited
RestContext.response + JSON.serialize()	ANY serializable object, including Map<String, Object>	You control serialization manually



 Great observation! You're right to be confused, but this **actually works correctly**. Let me explain why.

## Query Parameters vs URL Path Segments

The key difference is between:
1. **URL Path segments** (what `urlMapping` controls)
2. **Query parameters** (what comes after `?`)

### Your URL Breakdown

```
https://curious-koala-dn5cc9-dev-ed.trailblaze.my.site.com/services/apexrest/webservice?Name=United%20Oil
                                                                          ↑          ↑
                                                                   Path ends here   Query params start here
```

- **Path**: `/services/apexrest/webservice` ← This matches your `urlMapping='/webservice'`
- **Query params**: `?Name=United%20Oil` ← This is NOT part of the path!

## Why `*` is NOT Needed

The `*` in `urlMapping` is only for **capturing additional path segments**, not query parameters.

### Example 1: Your Current Setup (No `*` needed)
```apex
@RestResource(urlMapping='/webservice')  // No * needed!
global class publicWebService {
    @HttpGet
    global static ResponseWrapper getAccounts() {
        String accName = RestContext.request.params.get('Name');  // Query param
        // ...
    }
}
```

**These URLs work:**
```
✅ /webservice
✅ /webservice?Name=Acme
✅ /webservice?Name=Acme&Type=Customer
```

**These URLs would NOT work:**
```
❌ /webservice/123
❌ /webservice/accounts/456
```

### Example 2: When You WOULD Need `*`
```apex
@RestResource(urlMapping='/webservice/*')  // * captures path segments
global class publicWebService {
    @HttpGet
    global static ResponseWrapper getAccounts() {
        // Extract account ID from URL path
        String uri = RestContext.request.requestURI;
        // /services/apexrest/webservice/001xx000003DHP0
        String accountId = uri.substring(uri.lastIndexOf('/') + 1);
        // ...
    }
}
```

**These URLs work:**
```
✅ /webservice/
✅ /webservice/123
✅ /webservice/accounts/456/contacts
✅ /webservice/anything/you/want
```

**And query params still work too:**
```
✅ /webservice/123?details=true
```

## Visual Comparison

| URL Mapping | Matches | Doesn't Match |
|-------------|---------|---------------|
| `/webservice` | `/webservice`<br>`/webservice?Name=Acme` | `/webservice/123`<br>`/webservice/foo/bar` |
| `/webservice/*` | `/webservice/`<br>`/webservice/123`<br>`/webservice/123?Name=Acme`<br>`/webservice/foo/bar` | (Matches everything after `/webservice/`) |

## How Query Parameters Work

Query parameters are **always accessible** regardless of `urlMapping`:

```apex
// Works with both '/webservice' and '/webservice/*'
RestContext.request.params.get('Name')      // Gets ?Name=value
RestContext.request.params.get('Type')      // Gets ?Type=value
RestContext.request.params.get('AnyParam')  // Gets ?AnyParam=value
```

## When to Use `*`

Use `*` when you want **RESTful URLs with IDs in the path**:

```apex
@RestResource(urlMapping='/accounts/*')
global class AccountAPI {
    @HttpGet
    global static Account getAccount() {
        // URL: /accounts/001xx000003DHP0
        String uri = RestContext.request.requestURI;
        String accountId = uri.substring(uri.lastIndexOf('/') + 1);
        return [SELECT Id, Name FROM Account WHERE Id = :accountId];
    }
    
    @HttpDelete
    global static void deleteAccount() {
        // URL: /accounts/001xx000003DHP0
        String uri = RestContext.request.requestURI;
        String accountId = uri.substring(uri.lastIndexOf('/') + 1);
        delete [SELECT Id FROM Account WHERE Id = :accountId];
    }
}
```

**Python client for this:**
```python
# With * in urlMapping
def get_account(account_id):
    url = f"{BASE_URL}/accounts/{account_id}"  # ID in path
    response = requests.get(url, headers=HEADERS)
    return response.json()

def delete_account(account_id):
    url = f"{BASE_URL}/accounts/{account_id}"  # ID in path
    response = requests.delete(url, headers=HEADERS)
    return response.status_code
```

## Your Code is Correct!

Your current setup is perfect for what you're doing:
- You're using **query parameters** (`?Name=...`)
- Query parameters don't require `*` in `urlMapping`
- Your Python code correctly adds query params with `?Name=...`

**Summary:**
- **Path segments** (e.g., `/webservice/123`) require `*` in `urlMapping`
- **Query parameters** (e.g., `?Name=Acme`) work automatically without `*`
- Your code uses query parameters, so no `*` needed!

---
 Actually, **you CAN have query parameters in POST, PUT, PATCH, and DELETE methods!** This is a common misconception.

## Query Parameters Work With ALL HTTP Methods

Query parameters are part of the **URL**, not the HTTP method, so they work with any method:

### Apex Example - All Methods Support Query Params

```apex
@RestResource(urlMapping='/accounts/*')
global class AccountAPI {
    
    @HttpPost
    global static void createAccount() {
        // Query params work in POST!
        String source = RestContext.request.params.get('source');
        String campaign = RestContext.request.params.get('campaign');
        
        // Body data
        String body = RestContext.request.requestBody.toString();
        Account acc = (Account) JSON.deserialize(body, Account.class);
        
        // Use both query params and body
        acc.Description = 'Source: ' + source + ', Campaign: ' + campaign;
        insert acc;
    }
    
    @HttpPut
    global static void updateAccount() {
        // Query params work in PUT!
        Boolean sendEmail = Boolean.valueOf(
            RestContext.request.params.get('sendEmail')
        );
        
        String uri = RestContext.request.requestURI;
        String accountId = uri.substring(uri.lastIndexOf('/') + 1);
        
        // Update account from body
        String body = RestContext.request.requestBody.toString();
        Account acc = (Account) JSON.deserialize(body, Account.class);
        acc.Id = accountId;
        update acc;
        
        // Use query param
        if (sendEmail) {
            // Send notification email
        }
    }
    
    @HttpPatch
    global static void patchAccount() {
        // Query params work in PATCH!
        String updateType = RestContext.request.params.get('updateType');
        
        String uri = RestContext.request.requestURI;
        String accountId = uri.substring(uri.lastIndexOf('/') + 1);
        
        // Partial update based on query param
        // ...
    }
    
    @HttpDelete
    global static void deleteAccount() {
        // Query params work in DELETE!
        Boolean hardDelete = Boolean.valueOf(
            RestContext.request.params.get('hardDelete')
        );
        
        String uri = RestContext.request.requestURI;
        String accountId = uri.substring(uri.lastIndexOf('/') + 1);
        
        if (hardDelete) {
            delete [SELECT Id FROM Account WHERE Id = :accountId];
        } else {
            // Soft delete - just mark as inactive
            Account acc = new Account(Id = accountId, IsActive__c = false);
            update acc;
        }
    }
}
```

### Python Client - Calling with Query Params

```python
import requests
import json

BASE_URL = "https://your-instance.salesforce.com/services/apexrest/accounts"
HEADERS = {
    "Authorization": "Bearer YOUR_TOKEN",
    "Content-Type": "application/json"
}

# POST with query parameters
def create_account_with_source(account_data, source, campaign):
    url = f"{BASE_URL}?source={source}&campaign={campaign}"
    response = requests.post(url, headers=HEADERS, json=account_data)
    return response.status_code

# PUT with query parameters
def update_account(account_id, account_data, send_email=False):
    url = f"{BASE_URL}/{account_id}?sendEmail={send_email}"
    response = requests.put(url, headers=HEADERS, json=account_data)
    return response.status_code

# PATCH with query parameters
def patch_account(account_id, partial_data, update_type):
    url = f"{BASE_URL}/{account_id}?updateType={update_type}"
    response = requests.patch(url, headers=HEADERS, json=partial_data)
    return response.status_code

# DELETE with query parameters
def delete_account(account_id, hard_delete=False):
    url = f"{BASE_URL}/{account_id}?hardDelete={hard_delete}"
    response = requests.delete(url, headers=HEADERS)
    return response.status_code

# Usage examples
create_account_with_source(
    {"Name": "Acme Corp"},
    source="website",
    campaign="spring2024"
)

update_account(
    "001xx000003DHP0",
    {"Name": "Acme Corporation"},
    send_email=True
)

delete_account("001xx000003DHP0", hard_delete=False)
```

## When Are Query Parameters Used in Practice?

### ✅ Common Use Cases for Query Params in POST/PUT/DELETE

1. **Flags/Options** (not core data):
   ```
   POST /accounts?sendWelcomeEmail=true
   PUT /accounts/123?validate=false
   DELETE /accounts/123?cascade=true
   ```

2. **Metadata about the operation**:
   ```
   POST /records?source=import&batchId=abc123
   PUT /records/123?updatedBy=system
   ```

3. **Filtering or behavior modification**:
   ```
   DELETE /accounts?status=inactive  (bulk delete)
   POST /accounts?dryRun=true  (validation without saving)
   ```

4. **Pagination for bulk operations**:
   ```
   POST /accounts/bulk?limit=100&offset=0
   ```

### 📝 Best Practices

**Query parameters** are best for:
- Optional flags and settings
- Metadata about the request
- Filtering, sorting, pagination
- Non-sensitive data

**Request body** is best for:
- The primary data being created/updated
- Complex nested structures
- Sensitive information
- Large amounts of data

## Real-World Example: Combining Both

```apex
@HttpPost
global static void createAccounts() {
    RestRequest req = RestContext.request;
    RestResponse res = RestContext.response;
    
    // Query params for options
    Boolean validateOnly = Boolean.valueOf(req.params.get('validateOnly'));
    Boolean allOrNone = Boolean.valueOf(req.params.get('allOrNone'));
    String source = req.params.get('source');
    
    // Body for actual data
    String body = req.requestBody.toString();
    List<Account> accounts = (List<Account>) JSON.deserialize(
        body, 
        List<Account>.class
    );
    
    if (validateOnly) {
        // Just validate without saving
        Database.SaveResult[] results = Database.insert(accounts, false);
        Database.rollback(Database.setSavepoint());
        res.responseBody = Blob.valueOf(JSON.serialize(results));
        return;
    }
    
    // Actually create
    Database.SaveResult[] results = Database.insert(accounts, allOrNone);
    
    // Add source to all accounts
    if (String.isNotBlank(source)) {
        for (Account acc : accounts) {
            acc.Description = 'Source: ' + source;
        }
        update accounts;
    }
    
    res.responseBody = Blob.valueOf(JSON.serialize(results));
}
```

**Python client:**
```python
def create_accounts(accounts, validate_only=False, all_or_none=True, source=None):
    params = {
        'validateOnly': validate_only,
        'allOrNone': all_or_none
    }
    if source:
        params['source'] = source
    
    url = f"{BASE_URL}/accounts"
    response = requests.post(url, headers=HEADERS, json=accounts, params=params)
    return response.json()

# Usage
create_accounts(
    [{"Name": "Acme"}, {"Name": "Globex"}],
    validate_only=True,  # Just validate
    source="import"
)
```

## Summary

| Aspect | Answer |
|--------|--------|
| **Can POST have query params?** | ✅ YES |
| **Can PUT have query params?** | ✅ YES |
| **Can PATCH have query params?** | ✅ YES |
| **Can DELETE have query params?** | ✅ YES |
| **When to use them?** | For options, flags, metadata - not core data |
| **How to access in Apex?** | `RestContext.request.params.get('paramName')` |

**Query parameters work with ALL HTTP methods** - they're part of the URL, not tied to the HTTP verb!

---
 Excellent question! You're absolutely right - **you CAN send everything in the body**. So why use query parameters at all for POST/PUT/PATCH/DELETE? Let's explore the reasoning.

## You're Right: Body Can Do Everything

```apex
// Option 1: Everything in body
@HttpPost
global static void createAccount() {
    String body = RestContext.request.requestBody.toString();
    Map<String, Object> data = (Map<String, Object>) JSON.deserializeUntyped(body);
    
    String accountName = (String) data.get('accountName');
    Boolean sendEmail = (Boolean) data.get('sendEmail');
    String source = (String) data.get('source');
    // ... works perfectly fine
}
```

```python
# Python client - everything in body
requests.post(url, json={
    'accountName': 'Acme',
    'sendEmail': True,
    'source': 'website'
})
```

This works! So why bother with query parameters?

## Reasons to Use Query Parameters (Even in POST/PUT/PATCH/DELETE)

### 1. **Separation of Concerns: Data vs Metadata**

Query params help distinguish **what you're operating on** vs **how you're operating on it**:

```python
# Clear separation
POST /accounts?sendEmail=true&source=website
Body: {"name": "Acme", "phone": "555-1234"}
      ↑
      The actual account data

# vs everything mixed together
POST /accounts
Body: {"name": "Acme", "phone": "555-1234", "sendEmail": true, "source": "website"}
      ↑
      Is "sendEmail" an account field or a flag? Unclear!
```

**Problem with all-in-body**: What if Account has a field called `sendEmail` or `source`? Naming conflicts!

### 2. **RESTful Convention & API Clarity**

Query params signal "this modifies behavior, not the resource itself":

```python
# Immediately clear this is a dry run, not creating a "dryRun" account
POST /accounts?dryRun=true
Body: {"name": "Acme"}

# Unclear - is dryRun an account property?
POST /accounts
Body: {"name": "Acme", "dryRun": true}
```

### 3. **Caching & Logging**

Query parameters appear in:
- URL logs
- Browser history
- Proxy caches
- Analytics

```
# Easy to see in logs
POST /accounts?source=mobile_app&campaign=spring2024

# Hidden in body - need to inspect payload
POST /accounts
Body: {"name": "Acme", "source": "mobile_app"}
```

### 4. **Backwards Compatibility**

Adding query params doesn't break existing clients:

```python
# Old client still works
POST /accounts
Body: {"name": "Acme"}

# New client can use new feature
POST /accounts?sendWelcomeEmail=true
Body: {"name": "Acme"}
```

With body-only, you might break clients if they don't expect new fields.

### 5. **DELETE Method Limitation**

**DELETE traditionally shouldn't have a body** (though technically allowed):

```python
# ✅ Standard approach
DELETE /accounts/123?hardDelete=true

# ⚠️ Controversial - some HTTP clients/servers reject DELETE with body
DELETE /accounts/123
Body: {"hardDelete": true}
```

Many HTTP libraries and proxies don't handle DELETE with a body well.

### 6. **Idempotency & Debugging**

Query params make it easier to replay/test requests:

```bash
# Easy to copy-paste and test
curl -X POST "https://api.example.com/accounts?validate=true&source=test"

# Harder - need to format JSON body
curl -X POST "https://api.example.com/accounts" -d '{"name":"Acme","validate":true}'
```

## Real-World Comparison

### Scenario: Bulk Account Creation with Options

**Approach A: Query Params (Recommended)**
```python
POST /accounts?allOrNone=true&sendEmail=false&source=import&dryRun=false
Body: [
    {"name": "Acme Corp", "phone": "555-0100"},
    {"name": "Globex Inc", "phone": "555-0200"}
]
```

**Approach B: All in Body**
```python
POST /accounts
Body: {
    "allOrNone": true,
    "sendEmail": false,
    "source": "import",
    "dryRun": false,
    "accounts": [
        {"name": "Acme Corp", "phone": "555-0100"},
        {"name": "Globex Inc", "phone": "555-0200"}
    ]
}
```

**Issues with Approach B:**
- Less clear what's data vs options
- Requires wrapper object
- Harder to add new options without breaking structure
- Less intuitive for API consumers

## When to Use Body vs Query Params

| Use Query Parameters For | Use Body For |
|--------------------------|--------------|
| Flags/boolean options (`dryRun`, `validate`) | Core resource data |
| Metadata (`source`, `campaign`, `requestId`) | Complex nested structures |
| Behavior modification (`allOrNone`, `sendEmail`) | The actual entity being created/updated |
| Pagination (`limit`, `offset`) | Arrays/lists of data |
| Filtering (sometimes) | Sensitive information (passwords, tokens) |
| Non-sensitive data | Large text fields |

## Best Practice: Combine Both Thoughtfully

```apex
@HttpPost
global static void createAccounts() {
    RestRequest req = RestContext.request;
    RestResponse res = RestContext.response;
    
    // Query params for operational flags
    Boolean allOrNone = Boolean.valueOf(req.params.get('allOrNone') ?? 'true');
    Boolean sendEmail = Boolean.valueOf(req.params.get('sendEmail') ?? 'false');
    String source = req.params.get('source');
    
    // Body for actual data
    List<Account> accounts = (List<Account>) JSON.deserialize(
        req.requestBody.toString(),
        List<Account>.class
    );
    
    // Clear separation of concerns
    Database.SaveResult[] results = Database.insert(accounts, allOrNone);
    
    if (sendEmail && !accounts.isEmpty()) {
        // Send emails
    }
    
    res.responseBody = Blob.valueOf(JSON.serialize(results));
}
```

```python
# Clean, self-documenting API call
def create_accounts(accounts, all_or_none=True, send_email=False, source=None):
    params = {'allOrNone': all_or_none, 'sendEmail': send_email}
    if source:
        params['source'] = source
    
    response = requests.post(
        f"{BASE_URL}/accounts",
        headers=HEADERS,
        json=accounts,  # Clean account data
        params=params   # Clear operational flags
    )
    return response.json()
```

## Counter-Argument: When Body-Only Makes Sense

Sometimes putting everything in the body IS cleaner:

```apex
// GraphQL-style approach - everything in body
@HttpPost
global static void executeOperation() {
    Map<String, Object> request = (Map<String, Object>) JSON.deserializeUntyped(
        RestContext.request.requestBody.toString()
    );
    
    String operation = (String) request.get('operation');
    Map<String, Object> data = (Map<String, Object>) request.get('data');
    Map<String, Object> options = (Map<String, Object>) request.get('options');
    
    // Structured, but all in body
}
```

```python
requests.post(url, json={
    'operation': 'createAccounts',
    'data': [{'name': 'Acme'}, {'name': 'Globex'}],
    'options': {'allOrNone': True, 'sendEmail': False}
})
```

This is valid if your API design explicitly separates `data` from `options` in the body structure.

## My Recommendation

**Use query parameters for POST/PUT/PATCH/DELETE when:**
- They represent operational flags (not resource data)
- They're optional
- They're simple types (boolean, string, number)
- You want clear API semantics

**Use body when:**
- It's the core resource data
- It's complex/nested
- It's sensitive
- It's the primary purpose of the request

**In practice**: Most well-designed REST APIs use **both** - query params for behavior, body for data. It's about **clarity and convention**, not technical limitation.

---

 Great question! This is a controversial topic in REST API design. Let's explore it.

## Technically: YES, You CAN Send Body in GET

**HTTP specification doesn't prohibit GET requests with a body.** However, it's discouraged and problematic in practice.

### Apex - GET with Body (Technically Works)

```apex
@HttpGet
global static List<Account> searchAccounts() {
    RestRequest req = RestContext.request;
    
    // You CAN read the body in GET
    if (req.requestBody != null && req.requestBody.toString().length() > 0) {
        String body = req.requestBody.toString();
        Map<String, Object> filters = (Map<String, Object>) JSON.deserializeUntyped(body);
        
        String name = (String) filters.get('name');
        String type = (String) filters.get('type');
        Integer minRevenue = (Integer) filters.get('minRevenue');
        
        // Build dynamic query
        String query = 'SELECT Id, Name, Type FROM Account WHERE 1=1';
        if (String.isNotBlank(name)) {
            query += ' AND Name LIKE \'%' + String.escapeSingleQuotes(name) + '%\'';
        }
        // ... etc
        
        return Database.query(query);
    }
    
    return [SELECT Id, Name FROM Account LIMIT 10];
}
```

### Python - Sending Body with GET

```python
import requests

# Python requests library ALLOWS body in GET
response = requests.get(
    "https://api.example.com/accounts",
    headers={"Content-Type": "application/json"},
    json={
        "name": "Acme",
        "type": "Customer",
        "minRevenue": 1000000,
        "dateRange": {
            "start": "2024-01-01",
            "end": "2024-12-31"
        }
    }
)
```

**It technically works!** But...

## Why You SHOULDN'T Use Body in GET

### 1. **HTTP Semantics Violation**

RFC 7231 (HTTP specification) says:
> "A payload within a GET request message has no defined semantics; sending a payload body on a GET request might cause some existing implementations to reject the request."

GET is supposed to be **safe and idempotent** - only retrieving data, not sending it.

### 2. **Caching Breaks**

Caches (browsers, CDNs, proxies) ignore GET request bodies:

```python
# These would be cached as THE SAME request!
GET /accounts
Body: {"type": "Customer"}

GET /accounts  
Body: {"type": "Partner"}

# Cache sees: same URL, same method = same response!
```

### 3. **Infrastructure Problems**

Many tools/libraries ignore or strip GET bodies:

- **Load balancers**: May drop the body
- **Proxies**: Often ignore GET bodies
- **HTTP clients**: Some don't support it
- **Servers**: May reject it
- **Logging tools**: Won't capture body
- **API gateways**: May strip it

```python
# Some HTTP libraries don't even allow it
import urllib.request

# This WON'T work - urllib doesn't support GET with body
urllib.request.Request(
    url, 
    data=json.dumps({"filter": "value"}),  # Will raise error!
    method='GET'
)
```

### 4. **Browser Limitations**

```javascript
// Fetch API in browsers
fetch('/accounts', {
    method: 'GET',
    body: JSON.stringify({filter: 'value'})  // Often ignored or causes error!
})

// XMLHttpRequest
const xhr = new XMLHttpRequest();
xhr.open('GET', '/accounts');
xhr.send(JSON.stringify({filter: 'value'}));  // Undefined behavior
```

### 5. **API Gateway Issues**

```
AWS API Gateway: Ignores GET request bodies
Azure API Management: May reject GET with body
Salesforce Sites/Communities: May strip body
```

## Better Alternatives for Complex Queries

### Option 1: **Query Parameters** (Best for Simple Filters)

```python
# Simple filters
GET /accounts?type=Customer&minRevenue=1000000&name=Acme
```

```apex
@HttpGet
global static List<Account> getAccounts() {
    RestRequest req = RestContext.request;
    
    String type = req.params.get('type');
    String minRevenue = req.params.get('minRevenue');
    String name = req.params.get('name');
    
    String query = 'SELECT Id, Name FROM Account WHERE 1=1';
    if (String.isNotBlank(type)) {
        query += ' AND Type = :type';
    }
    // ... build query
    
    return Database.query(query);
}
```

**Limitation**: URL length limits (~2000 chars for most browsers)

### Option 2: **POST for Search** (Best for Complex Queries) ✅

```python
# Use POST /search or POST /accounts/search
POST /accounts/search
Body: {
    "filters": {
        "type": "Customer",
        "minRevenue": 1000000,
        "name": "Acme",
        "dateRange": {
            "start": "2024-01-01",
            "end": "2024-12-31"
        }
    },
    "sort": {"field": "Name", "order": "ASC"},
    "pagination": {"limit": 50, "offset": 0}
}
```

```apex
@RestResource(urlMapping='/accounts/search')
global class AccountSearchAPI {
    
    global class SearchRequest {
        public Map<String, Object> filters;
        public Map<String, String> sort;
        public Map<String, Integer> pagination;
    }
    
    @HttpPost
    global static List<Account> searchAccounts() {
        String body = RestContext.request.requestBody.toString();
        SearchRequest searchReq = (SearchRequest) JSON.deserialize(
            body, 
            SearchRequest.class
        );
        
        // Build complex query from filters
        String query = buildQuery(searchReq.filters);
        
        // Apply sorting
        if (searchReq.sort != null) {
            query += ' ORDER BY ' + searchReq.sort.get('field') + ' ' + searchReq.sort.get('order');
        }
        
        // Apply pagination
        if (searchReq.pagination != null) {
            query += ' LIMIT ' + searchReq.pagination.get('limit');
            query += ' OFFSET ' + searchReq.pagination.get('offset');
        }
        
        return Database.query(query);
    }
    
    private static String buildQuery(Map<String, Object> filters) {
        // Complex query building logic
        return 'SELECT Id, Name, Type, AnnualRevenue FROM Account WHERE 1=1';
    }
}
```

**Advantages:**
- ✅ No caching issues
- ✅ Works everywhere
- ✅ No URL length limits
- ✅ Clear semantics
- ✅ Logging/debugging friendly

### Option 3: **Saved Searches/Query IDs**

```python
# Step 1: Create saved search
POST /searches
Body: {"filters": {...}, "name": "my-complex-query"}
Response: {"searchId": "abc123"}

# Step 2: Use saved search
GET /accounts?searchId=abc123
```

```apex
// Store complex queries, retrieve with simple ID
@HttpGet
global static List<Account> getAccounts() {
    String searchId = RestContext.request.params.get('searchId');
    
    if (String.isNotBlank(searchId)) {
        SavedSearch__c search = [
            SELECT Filters__c 
            FROM SavedSearch__c 
            WHERE Id = :searchId
        ];
        
        // Apply saved filters
        Map<String, Object> filters = (Map<String, Object>) 
            JSON.deserializeUntyped(search.Filters__c);
        
        return executeSearch(filters);
    }
    
    return [SELECT Id, Name FROM Account LIMIT 10];
}
```

### Option 4: **GraphQL** (Purpose-Built for Complex Queries)

```python
# GraphQL POST request
POST /graphql
Body: {
    "query": """
        query {
            accounts(
                where: {
                    type: "Customer",
                    minRevenue: 1000000,
                    name_contains: "Acme"
                },
                orderBy: {name: ASC},
                limit: 50
            ) {
                id
                name
                revenue
            }
        }
    """
}
```

## Real-World Examples

### Elasticsearch (POST for Search)
```python
# Elasticsearch uses POST for complex searches
POST /accounts/_search
Body: {
    "query": {
        "bool": {
            "must": [
                {"match": {"name": "Acme"}},
                {"range": {"revenue": {"gte": 1000000}}}
            ]
        }
    }
}
```

### Google APIs (Query Params + POST)
```python
# Simple: Query params
GET /drive/files?q=name contains 'photo'

# Complex: POST with body
POST /drive/files/search
Body: {
    "query": "name contains 'photo' and mimeType = 'image/jpeg'"
}
```

## Summary Table

| Approach | Pros | Cons | Use When |
|----------|------|------|----------|
| **GET with body** | Can send complex data | Breaks caching, ignored by proxies, non-standard | ❌ Never |
| **GET with query params** | Standard, cacheable | URL length limits, complex encoding | Simple filters (< 5 params) |
| **POST /search** | No limits, works everywhere, clear intent | Not "pure" REST | ✅ Complex queries |
| **Saved searches** | Clean URLs, reusable | Extra complexity | Frequent complex queries |
| **GraphQL** | Purpose-built for this | Learning curve, different paradigm | Flexible query needs |

## My Recommendation

**For complex queries in Salesforce/Apex:**

```apex
// ✅ RECOMMENDED
@RestResource(urlMapping='/accounts/search')
global class AccountSearchAPI {
    @HttpPost
    global static List<Account> search() {
        // Complex search logic with body
    }
}
```

```python
# Python client
def search_accounts(filters, sort=None, pagination=None):
    response = requests.post(
        f"{BASE_URL}/accounts/search",
        headers=HEADERS,
        json={
            'filters': filters,
            'sort': sort,
            'pagination': pagination
        }
    )
    return response.json()

# Usage
accounts = search_accounts(
    filters={'type': 'Customer', 'minRevenue': 1000000},
    sort={'field': 'Name', 'order': 'ASC'},
    pagination={'limit': 50, 'offset': 0}
)
```

**Bottom line**: While GET with body is *technically possible*, it's a **bad practice**. Use POST for complex searches instead - it's what everyone else does (Elasticsearch, MongoDB, etc.) and it works reliably everywhere.

Does this answer your question about GET with body?

---

 Yes, exactly! It sounds contradictory, but **using POST for complex queries (retrieval) is a widely accepted practice** when GET isn't sufficient. Let me clarify this apparent contradiction.

## The Semantic Conflict

**Ideally in REST:**
- GET = Retrieve data (read-only, idempotent, cacheable)
- POST = Create/modify data (not idempotent)

**In practice:**
- POST is also used for "complex GET operations" when GET's limitations are hit

## Why This Is Acceptable

### 1. **POST Can Be Used for "Operations"**

The HTTP spec allows POST for operations that don't fit other methods:

> "POST serves many useful purposes in HTTP, including... processing a block of data... **performing a search**" - RFC 7231

POST isn't just for "creating" - it's for **any operation that needs a request body**.

### 2. **Common Industry Pattern**

Major APIs use POST for search/query operations:

```python
# Elasticsearch - POST for search
POST /_search
Body: {"query": {...}}

# MongoDB Atlas API - POST for find
POST /action/find
Body: {"filter": {...}}

# Azure Cognitive Search - POST for search
POST /indexes/myindex/docs/search
Body: {"search": "...", "filter": "..."}

# Google Cloud - POST for search
POST /v1/projects/{project}/locations/{location}:search
Body: {"query": {...}}
```

This is **standard practice**, not a hack!

## How to Name POST-for-Search Endpoints

Use clear naming to indicate it's a read operation:

### ✅ Good Names

```apex
@RestResource(urlMapping='/accounts/search')  // Clear: searching
@RestResource(urlMapping='/accounts/query')   // Clear: querying
@RestResource(urlMapping='/accounts/filter')  // Clear: filtering
@RestResource(urlMapping='/accounts/_search') // Elasticsearch style
@RestResource(urlMapping='/accounts:search')  // Google API style
```

```python
POST /accounts/search      # ✅ Clear intent
POST /accounts/query       # ✅ Clear intent
POST /accounts/filter      # ✅ Clear intent
POST /accounts/_search     # ✅ Elasticsearch convention
POST /accounts:search      # ✅ Google convention
```

### ❌ Confusing Names

```python
POST /accounts             # ❌ Looks like creating accounts
POST /accountData          # ❌ Unclear what this does
POST /getAccounts          # ❌ "get" in POST is confusing
```

## Full Salesforce Example: POST for Search

```apex
@RestResource(urlMapping='/accounts/search')
global class AccountSearchAPI {
    
    global class SearchRequest {
        public Map<String, Object> filters;
        public String sortBy;
        public String sortOrder;
        public Integer pageSize;
        public Integer pageNumber;
    }
    
    global class SearchResponse {
        public List<Account> records;
        public Integer totalCount;
        public Integer pageSize;
        public Integer pageNumber;
        public Boolean hasMore;
    }
    
    @HttpPost
    global static SearchResponse search() {
        RestRequest req = RestContext.request;
        RestResponse res = RestContext.response;
        
        try {
            SearchRequest searchReq = (SearchRequest) JSON.deserialize(
                req.requestBody.toString(),
                SearchRequest.class
            );
            
            // Build dynamic SOQL
            String whereClause = buildWhereClause(searchReq.filters);
            String orderBy = buildOrderBy(searchReq.sortBy, searchReq.sortOrder);
            Integer pageSize = searchReq.pageSize != null ? searchReq.pageSize : 50;
            Integer offset = searchReq.pageNumber != null ? (searchReq.pageNumber - 1) * pageSize : 0;
            
            // Count query for total
            String countQuery = 'SELECT COUNT() FROM Account' + whereClause;
            Integer totalCount = Database.countQuery(countQuery);
            
            // Data query
            String dataQuery = 'SELECT Id, Name, Type, Industry, AnnualRevenue FROM Account' 
                             + whereClause + orderBy 
                             + ' LIMIT ' + pageSize + ' OFFSET ' + offset;
            List<Account> accounts = Database.query(dataQuery);
            
            // Build response
            SearchResponse response = new SearchResponse();
            response.records = accounts;
            response.totalCount = totalCount;
            response.pageSize = pageSize;
            response.pageNumber = searchReq.pageNumber != null ? searchReq.pageNumber : 1;
            response.hasMore = (offset + pageSize) < totalCount;
            
            res.statusCode = 200;
            return response;
            
        } catch (Exception e) {
            res.statusCode = 400;
            SearchResponse errorResponse = new SearchResponse();
            errorResponse.records = new List<Account>();
            errorResponse.totalCount = 0;
            return errorResponse;
        }
    }
    
    private static String buildWhereClause(Map<String, Object> filters) {
        if (filters == null || filters.isEmpty()) {
            return '';
        }
        
        List<String> conditions = new List<String>();
        
        if (filters.containsKey('name')) {
            String name = String.escapeSingleQuotes((String) filters.get('name'));
            conditions.add('Name LIKE \'%' + name + '%\'');
        }
        
        if (filters.containsKey('type')) {
            String type = String.escapeSingleQuotes((String) filters.get('type'));
            conditions.add('Type = \'' + type + '\'');
        }
        
        if (filters.containsKey('minRevenue')) {
            conditions.add('AnnualRevenue >= ' + filters.get('minRevenue'));
        }
        
        if (filters.containsKey('industry')) {
            String industry = String.escapeSingleQuotes((String) filters.get('industry'));
            conditions.add('Industry = \'' + industry + '\'');
        }
        
        return conditions.isEmpty() ? '' : ' WHERE ' + String.join(conditions, ' AND ');
    }
    
    private static String buildOrderBy(String sortBy, String sortOrder) {
        if (String.isBlank(sortBy)) {
            return ' ORDER BY Name ASC';
        }
        
        String order = String.isBlank(sortOrder) ? 'ASC' : sortOrder.toUpperCase();
        return ' ORDER BY ' + sortBy + ' ' + order;
    }
}
```

## Python Client

```python
import requests
from typing import Optional, Dict, List

BASE_URL = "https://your-instance.salesforce.com/services/apexrest"
HEADERS = {
    "Authorization": "Bearer YOUR_TOKEN",
    "Content-Type": "application/json"
}

def search_accounts(
    filters: Optional[Dict] = None,
    sort_by: str = "Name",
    sort_order: str = "ASC",
    page_size: int = 50,
    page_number: int = 1
) -> Dict:
    """
    Search accounts using POST (not GET) due to complex query requirements.
    
    Args:
        filters: Dictionary of filter criteria
        sort_by: Field name to sort by
        sort_order: ASC or DESC
        page_size: Number of records per page
        page_number: Page number (1-indexed)
    
    Returns:
        Dictionary with records, totalCount, pageSize, pageNumber, hasMore
    """
    url = f"{BASE_URL}/accounts/search"
    
    payload = {
        "filters": filters or {},
        "sortBy": sort_by,
        "sortOrder": sort_order,
        "pageSize": page_size,
        "pageNumber": page_number
    }
    
    response = requests.post(url, headers=HEADERS, json=payload)
    response.raise_for_status()
    return response.json()


# Example usage
if __name__ == "__main__":
    # Simple search
    results = search_accounts(
        filters={"type": "Customer"}
    )
    print(f"Found {results['totalCount']} customers")
    
    # Complex search
    results = search_accounts(
        filters={
            "name": "Acme",
            "type": "Customer",
            "minRevenue": 1000000,
            "industry": "Technology"
        },
        sort_by="AnnualRevenue",
        sort_order="DESC",
        page_size=25,
        page_number=1
    )
    
    print(f"Total: {results['totalCount']}")
    print(f"Page {results['pageNumber']} of {results['totalCount'] // results['pageSize'] + 1}")
    print(f"Has more: {results['hasMore']}")
    
    for account in results['records']:
        print(f"- {account['Name']}: ${account.get('AnnualRevenue', 0):,}")
    
    # Pagination
    if results['hasMore']:
        next_page = search_accounts(
            filters=results['filters'],
            page_number=results['pageNumber'] + 1
        )
```

## When to Use POST vs GET for Retrieval

| Scenario | Method | Reason |
|----------|--------|--------|
| Simple filter (1-3 params) | GET | `GET /accounts?type=Customer&status=Active` |
| 4-10 simple params | GET | `GET /accounts?type=Customer&industry=Tech&...` (still manageable) |
| 10+ params | POST | URL too long, use `POST /accounts/search` |
| Complex nested filters | POST | Can't express in query string |
| Date ranges, arrays | POST | Hard to encode in URL |
| User saves/shares query | GET | Shareable URL is valuable |
| Dynamic query builder UI | POST | Complex JSON structure needed |

## REST Purist vs Pragmatic Approach

### REST Purist Says:
> "POST is for mutations! Use GET for all retrievals! If GET doesn't work, your API design is wrong!"

### Pragmatic Developer Says:
> "POST for complex searches is industry-standard. It works, it's clear, and everyone does it. Ship it!"

**Most developers follow the pragmatic approach** ✅

## Alternative: GraphQL

If you're doing lots of complex queries, consider GraphQL:

```python
# GraphQL always uses POST, even for queries
POST /graphql
Body: {
    "query": """
        query SearchAccounts($filters: AccountFilters!) {
            accounts(filters: $filters) {
                id
                name
                revenue
            }
        }
    """,
    "variables": {
        "filters": {
            "type": "Customer",
            "minRevenue": 1000000
        }
    }
}
```

GraphQL explicitly uses POST for everything (queries and mutations), removing the semantic confusion.

## Summary

**Yes, use POST for complex queries!** It's not "POST for GET" - it's:
- **POST for search operations**
- **POST for query operations**  
- **POST for filter operations**

This is **standard practice**, not a hack. Just make sure:
1. ✅ Use clear endpoint names (`/search`, `/query`, `/filter`)
2. ✅ Return appropriate HTTP status (200, not 201)
3. ✅ Document it clearly ("This POST endpoint performs a search")
4. ✅ Don't modify data in these endpoints
5. ✅ Consider idempotency (same request = same response)

Does this clarify the "POST for GET" pattern?

