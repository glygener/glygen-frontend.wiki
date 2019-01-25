# User tracking and activity logging

### Overview
To understand errors on our website and to get certain usage statistics, tracking user's activity on the website is a important. Analysis of this user acitivity data also helps in creating individually focused recommendations. Details like page visited, certain navigational click events, errors, etc. are sent to the Web service.

## How it works?
The main processing is handled by the javascript file activity_tracker.js <br/>
It's included in every page of the website and there's a `body onload` call to it's tracking function. This `<body onload="tracking()">` call makes sure that there is always a pop up prompt unless the user has selected a choice and also makes sure the page visits are logged before any user click events.

Now this is a two step process;
1. The user is prompted with a choice of being tracked or not where they are assigned a **user ID**.
2. The **logging** happens in the background.

### Assigning User ID
The user is given a choice whether they want their activity on the website to be tracked or not.
* If the user selects "Allow" then a unique ID is assigned and stored in the localStorage() of the user's browser.
* If the user doesn't make a choice then the user is assigned "Undecided" as the ID.
* Else the user is assigned "Anonymous" as an ID.

This ID is stored in the localStorage of the browser, also referred as the HTML5 Web Storage.

### Logging activity
On various events and interactions (mentioned in detail further below) on the webpage `activityTracker()` function is triggered. <br/>
This function collects the following data and sends to the server over an ajax connection;
* "id": Search list or Detail ID. It's empty if the page being logged doesn't have an ID.
* "user": The user ID assigned
* "type": type of log event ("user" or "error")
* "page": current page path after the domain URL
* "message": This is a message describing a log. It's empty for only page visit logs.

The `type`, `id`, and `message` are sent from the respective events of pages to this function.

## What is being logged?
To start with, every page visit is logged using the `<body onload="tracking()">` call. And any further interaction with the page elements is logged as well.
### Choice given to the user
As explained above a choice in a banner at the top of the page is given to the user for being logged.
* If the user clicks "**Allow**" then the following is sent to the web service: 
  ```javascript
  {id: "", user: "9ohs3u6dser0r0s3bhenfgq7jbld8tmd", type: "user", page: "index.html", message: "Enabled Logging"}
  ```
* If the user clicks "**Don't Allow**" then the following is sent to the web service:
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "glygen_settings.html", message: "Disabled Logging"}
  ```
The log events for every page are as follows:
### 1. index.html
#### Home init WS (homepage.js)
  success is not being explicitly logged as homepage visit is already logged by the `onload` page visit call.

  error:
  ```javascript
  {id: "", user: "Anonymous", type: "error", page: "index.html", message: err + ": " + errorThrown + ": home_init WS error"}
  ```

#### Try Me Questions (try_me.js)
*  Try me ajax failure
   ```javascript
   {id: "", user: "Anonymous", type: "error", page: "index.html", message: "Try me failure"}
   ```

1. What are the enzymes involved in the biosynthesis of Man5 in human?
   ```javascript
   {id: "G55220VL", user: "Anonymous", type: "user", page: "index.html", message: "Try me - Q1 - Man5 BioEnzyme"}
   ```
   error:
   ```javascript
   {id: "G55220VL", user: "Anonymous", type: "error", page: "index.html", message: "Try me - Q1 - Man5 BioEnzyme: no result found"}
   ```

2. Which proteins have been shown to bear a bi-antennary fully sialated N-Glycan and which site is this glycan attached to?
   ```javascript
   {id: "G73866ZM", user: "Anonymous", type: "user", page: "index.html", message: "Try me - Q2 - bi-antennary fully sialated N-Glycan"}
   ```
   error:
   ```javascript
   {id: "G73866ZM", user: "Anonymous", type: "error", page: "index.html", message: "Try me - Q2 - bi-antennary fully sialated N-Glycan: no result found"}
   ```

3. Which glycans might have been synthesized in mouse using Mgat1?
   ```javascript
   {id: "", user: "Anonymous", type: "user", page: "index.html", message: "Try me - Q3 - glycans in mouse using MGAT1"}
   ```
   no result found on server:
   ```javascript
   {id: "", user: "Anonymous", type: "user", page: "index.html", message: "Try me - Q3 - glycans in mouse using MGAT1: no result found"}
   ```
   error:
   ```javascript
   {id: "", user: "Anonymous", type: "error", page: "index.html", message: "Try me - Q3 - glycans in mouse using MGAT1: "+results.error_code}
   ```

### 2. glycan_search.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "glycan_search.html", message: ""}
  ```
#### Simplified Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycan_search.html", message: "Performing Simplified Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycan_search.html", message: "Simplified Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "glycan_search.html", message: "Simplified Search: no result found for query={...}"}
   ```
#### Advanced Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycan_search.html", message: "Performing Advanced Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycan_search.html", message: "Advanced Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "glycan_search.html", message: "Advanced Search: no result found for query={...}"}
   ```
(Successful server response is not logged for search pages as they are redirected to the list page.)
### 3. protein_search.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "protein_search.html", message: ""}
  ```
#### Simplified Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "protein_search.html", message: "Performing Simplified Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "protein_search.html", message: "Simplified Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "protein_search.html", message: "Simplified Search: no result found for query={...}"}
   ```
#### Advanced Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "protein_search.html", message: "Performing Advanced Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "protein_search.html", message: "Advanced Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "protein_search.html", message: "Advanced Search: no result found for query={...}"}
   ```
(Successful server response is not logged for search pages as they are redirected to the list page.)
### 4. glycoprotein_search.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "glycoprotein_search.html", message: ""}
  ```
#### Simplified Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycoprotein_search.html", message: "Performing Simplified Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycoprotein_search.html", message: "Simplified Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "glycoprotein_search.html", message: "Simplified Search: no result found for query={...}"}
   ```
#### Advanced Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycoprotein_search.html", message: "Performing Advanced Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycoprotein_search.html", message: "Advanced Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "glycoprotein_search.html", message: "Advanced Search: no result found for query={...}"}
   ```
(Successful server response is not logged for search pages as they are redirected to the list page.)
### 5. All Search pages Ajax errors
* searchInitFailure() in the utility.js file
  ```javascript
  {id: "", user: "Anonymous", type: "error", page: "glycan_search.html", message: err + ": " + errorThrown + ": search_init WS error"}
  ```
* ajaxSearchFailure() in the utility.js file
  ```javascript
  {id: "", user: "Anonymous", type: "error", page: "protein_search.html", message: err + ": " + errorThrown}
  ```
### 6. glycan_list.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "glycan_list.html", message: ""}
  ```
* Success
  ```javascript
  {id: "c206386ebc720a6f3dbe70d3e623267f", user: "Anonymous", type: "user", page: "glycan_list.html", message: "successful response "+ question +" (page: 1, sort: mass, dir: undefined, limit: 10)"}
  ```
* error_code
  ```javascript
  {id: list_id, user: "Anonymous", type: "error", page: "glycan_list.html", message: "error code: " + data.code +" (page: "+ page+", sort: "+ sort+", dir: "+ dir+", limit: "+ limit +")"}
  ```
* error
  ```javascript
  {id: list_id, user: "Anonymous", type: "error", page: "glycan_list.html", message: err + ": " + response_error_code_message + " (page: "+ page+", sort: "+ sort+", dir: "+ dir+", limit: "+ limit +")"}
  // example: 
  {id: "c206386ebc720a6f3dlbe70d3e623267f", user: "Anonymous", type: "error", page: "glycan_list.html", message: "500: non-existent-search-results (page: 1, sort: mass, dir: undefined, limit: 10)"}
  ```
* Modify search
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "glycan_list.html", message: "edit search"}
  ```
* [pagination table logs](Logging-user-activity#all-list-pages-pagination)

### 7. protein_list.html
This is the same as above glycan_list.html with `{..., "page": "protein_list.html"}`.

### 8. glycoprotein_list.html
This is the same as above glycan_list.html with `{..., "page": "glycoprotein_list.html"}`.

### All list pages' Pagination
* Change page limit
  ```javascript
  {id: "7400e913bc0e83f180ec5da53f3d3ec1", user: "Anonymous", type: "user", page: "glycan_list.html", message: "page limit: 20"}
  ```
* going to next page / previous page / selecting a page from the dropdown.
  ```javascript
  {id: "7400e913bc0e83f180ec5da53f3d3ec1", user: "Anonymous", type: "user", page: "glycan_list.html", message: "page: 14"}
  ```
* sorting the table
  ```javascript
  {id: "7400e913bc0e83f180ec5da53f3d3ec1", user: "Anonymous", type: "user", page: "glycan_list.html", message: "sort: mass"}
  ```
* These are followed by the regular success or error response log
```javascript
  {id: "7400e913bc0e83f180ec5da53f3d3ec1", user: "Anonymous", type: "user", page: "glycan_list.html", message: "successful response (page: 14, sort: mass, dir: desc, limit: 20)"}
  ```

### 9. glycan_detail.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "glycan_detail.html", message: ""}
  ```
* success
  ```javascript
  {id: glytoucan_ac, user: "Anonymous", type: "user", page: "glycan_detail.html", message:"successful response"}
  // example:
  {id: "G17689DH", user: "Anonymous", type: "user", page: "glycan_detail.html", message: "successful response"}
  ```
* error code:
  ```javascript
  {id: glytoucan_ac, user: "Anonymous", type: "error", page: "glycan_detail.html", message: response.error_code}
  ```
* Ajax error:
  ```javascript
  {id: glytoucan_ac, user: "Anonymous", type: "error", page: "glycan_detail.html", message: err + ": " + response_error_message}
  // example:
  {id: "G72373YW9", user: "Anonymous", type: "error", page: "glycan_detail.html", message: "500: non-existent-record"}
  ```

### 10. protein_detail.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "protein_detail.html", message: ""}
  ```
* success
  ```javascript
  {id: uniprot_canonical_ac, user: "Anonymous", type: "user", page: "protein_detail.html", message:"successful response"}
  ```
* error code:
  ```javascript
  {id: uniprot_canonical_ac, user: "Anonymous", type: "error", page: "protein_detail.html", message: response.error_code}
  ```
* Ajax error:
  ```javascript
  {id: uniprot_canonical_ac, user: "Anonymous", type: "error", page: "protein_detail.html", message: err + ": " + response_error_message}
  ```

### 11. glycoprotein_detail.html
The same as [protein_detail](Logging-user-activity#10-protein_detailhtml) as it calls the same protein_detail.js file. just the page value will be `{..., page: "glycoprotein_detail.html", ...}`

### 12. quick_search.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "quick_search.html", message: "page access"}
  ```

### 13. quick_protein_list.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "quick_protein_list.html", message: ""}
  ```
* Success
  ```javascript
  {id: "c206386ebc720a6f3dbe70d3e623267f", user: "Anonymous", type: "user", page: "quick_protein_list.html", message: "successful response "+ question +" (page: 1, sort: protein_name, dir: asc, limit: 10)"}
  ```
* Modify search
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "quick_protein_list.html", message: "edit search"}
  ```
* Sorting the table
  ```javascript
  {id: "c206386ebc720a6f3dbe70d3e623267f", user: "Anonymous", type: "user", page: "quick_protein_list.html", message: "sort: "+ sort}
  ```
* error_code
  ```javascript
  {id: list_id, user: "Anonymous", type: "error", page: "quick_protein_list.html", message: "error code: " + data.code +" (page: "+ page+", sort: "+ sort+", dir: "+ dir+", limit: "+ limit +")"}
  ```
* error
  ```javascript
  {id: list_id, user: "Anonymous", type: "error", page: "quick_protein_list.html", message: err + ": " + response_error_code_message + " (page: "+ page+", sort: "+ sort+", dir: "+ dir+", limit: "+ limit +")"}
  ```
* [pagination table logs](Logging-user-activity#all-list-pages-pagination)

### 14. locus_list.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "locus_list.html", message: ""}
  ```
* Success
  ```javascript
  {id: "dc6c48316a12e3f4a3bcb0bd4b9e0d76", user: "Anonymous", type: "user", page: "locus_list.html", message: "successful response QUESTION_3 (page: 1, sort: uniprot_canonical_ac, dir: desc, limit: 10)"}
  ```
* detail [+] click of every row in the list.
  ```javascript
  {id: "dc6c48316a12e3f4a3bcb0bd4b9e0d76", user: "Anonymous", type: "user", page: "locus_list.html", message: "Detail view of Q9H553-1"}
  ```
* Modify search
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "locus_list.html", message: "edit search"}
  ```
* error_code
  ```javascript
  {id: list_id, user: "Anonymous", type: "error", page: "locus_list.html", message: "error code: " + data.code +" (page: "+ page+", sort: "+ sort+", dir: "+ dir+", limit: "+ limit +")"}
  ```
* error
  ```javascript
  {id: list_id, user: "Anonymous", type: "error", page: "locus_list.html", message: err + ": " + response_error_code_message + " (page: "+ page+", sort: "+ sort+", dir: "+ dir+", limit: "+ limit +")"}
  ```
* [pagination table logs](Logging-user-activity#all-list-pages-pagination)

### 15. protein_orthologus.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "protein_orthologus.html", message: ""}
  ```
* Success
  ```javascript
  {id: "c206386ebc720a6f3dbe70d3e623267f", user: "Anonymous", type: "user", page: "protein_orthologus.html", message: "successful response "+ question +" (page: 1, sort: protein_name, dir: asc, limit: 10)"}
  ```
* Modify search
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "protein_orthologus.html", message: "edit search"}
  ```
* error_code
  ```javascript
  {id: list_id, user: "Anonymous", type: "error", page: "protein_orthologus.html", message: "error code: " + data.code +" (page: "+ page+", sort: "+ sort+", dir: "+ dir+", limit: "+ limit +")"}
  ```
* error
  ```javascript
  {id: list_id, user: "Anonymous", type: "error", page: "protein_orthologus.html", message: err + ": " + response_error_code_message + " (page: "+ page+", sort: "+ sort+", dir: "+ dir+", limit: "+ limit +")"}
  ```
* [pagination table logs](Logging-user-activity#all-list-pages-pagination)

### 16. quick_glycan_list.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "quick_glycan_list.html", message: ""}
  ```
* Success
  ```javascript
  {id: "c206386ebc720a6f3dbe70d3e623267f", user: "Anonymous", type: "user", page: "quick_glycan_list.html", message: "successful response "+ question +" (page: 1, sort: mass, dir: undefined, limit: 10)"}
  ```
* error_code
  ```javascript
  {id: list_id, user: "Anonymous", type: "error", page: "quick_glycan_list.html", message: "error code: " + data.code +" (page: "+ page+", sort: "+ sort+", dir: "+ dir+", limit: "+ limit +")"}
  ```
* error
  ```javascript
  {id: list_id, user: "Anonymous", type: "error", page: "quick_glycan_list.html", message: err + ": " + response_error_code_message + " (page: "+ page+", sort: "+ sort+", dir: "+ dir+", limit: "+ limit +")"}
  // example: 
  {id: "c206386ebc720a6f3dlbe70d3e623267f", user: "Anonymous", type: "error", page: "quick_glycan_list.html", message: "500: non-existent-search-results (page: 1, sort: mass, dir: undefined, limit: 10)"}
  ```
* Modify search
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "quick_glycan_list.html", message: "edit search"}
  ```
* [pagination table logs](Logging-user-activity#all-list-pages-pagination)

### 17. contact.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "contact.html", message: ""}
  ```
* Success case is not logged.
* Error_code response
  ```javascript
  {id: "", user: "Anonymous", type: "error", page: "contact.html", message: "contact form: "+response_messageText}
  ```
* Ajax response error
  ```javascript
  {id: "", user: "Anonymous", type: "error", page: "contact.html", message: err + ": " + errorThrown}
  ```
### 18. download for all list and detail pages
* download success
  ```javascript
  {id: detail_ID/list_ID, user: "Anonymous", type: "user", page: "glycan_detail.html", message: "successful download"}
  ```
* error:
  ```javascript
  {id: detail_ID/list_ID, user: "Anonymous", type: "error", page: "protein_list.html", message: "Download error: "+ error_code_message}
  ```

### 19. glygen_settings.html (My GlyGen)
Here the `tracking()` function is not called in the `<body>` tag, instead it's called in a `<script>` tag at the end of the file. This was done because onload call was making some elements of this page to function improperly.
* The toggle button logs the messages the same as the [choice option in the banner](Logging-user-activity#choice-given-to-the-user)
### 20. about.html / resources.html / feedback.html
Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "about.html", message: ""}
  ```

***

## javascript error logs
A window.onerror() function logs error cases occuring due to syntax or code errors in the front-end JavaScript. (Mozilla Firefox gives the best description and location of error).

```javascript
{id: "", user: "Anonymous", type: "error", page: "index.html", message: "JS Error: " + msg + "\nurl: " + url + "\nline: " + line}
// example:
{id: "", user: "Anonymous", type: "error", page: "resources.html", message: "JS Error: ReferenceError: ws_base is not defined\nurl: http://localhost:8888/glygen-frontend/Front-End/src/js/ws_url.js\nline: 13"}
```
The 'id' will be of the respective list/detail page for other pages it'll be empty. It takes this ID from the url.
The message will contain the description of error, file in which error occured, the loc where error occured.

This location of error is not perfectly correct for all browsers, every browser may generate a different message. The most accurate message is generated by Mozilla Firefox.