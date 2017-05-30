# Table of Contents: 
* [Set up environment](#Set-up-environment)
* [Getting images from Google Search](#Getting-images-from-Google-Search)

# Set up environment
## Python environment
* install Anaconda https://www.continuum.io/downloads with python 3
* open terminal/cmd
    * windows: Win+r => type 'cmd' => press enter
* run 
```
conda install -c conda-forge urllib3[secure]
```
   - or ``conda install certifi`` if original ``urllib3`` installation was without ``[secure]``
* for other required packages, can search https://anaconda.org/ for package name to find repository (the ``-c`` argument)

# Getting images from Google Search
* Register to get an API key [here](https://developers.google.com/custom-search/json-api/v1/introduction#identify_your_application_to_google_with_api_key)
    - this will be the 'key' parameter
* Create a search engine in the [control panel](https://cse.google.com/all)
    - this will be the 'cx' parameter
    - use engine settings to specify that image results are required
* Follow [the documentation](https://developers.google.com/custom-search/json-api/v1/using_rest) to issue a get request to https://www.googleapis.com/customsearch/v1, specifying (at least) the API key, search engine id and query, e.g. 
```
GET https://www.googleapis.com/customsearch/v1?key=INSERT_YOUR_API_KEY&cx=017576662512468239146:omuauf_lfve&q=lectures
```
* Parse the json result, e.g. using ``urllib3`` in python
```
response = http.request('GET', 'https://www.googleapis.com/customsearch/v1?key=INSERT_YOUR_API_KEY&cx=017576662512468239146:omuauf_lfve&q=lectures'); 
qres = json.loads(response.data.decode('utf-8')); 
```
* Acess image urls and download one by one, e.g. using ``urllib.request`` (**not** ``urllib3``) 
```
src = qres ['items'][0]['pagemap']['cse_image'][0]['src']; 
data = urllib.request.urlretrieve(src, "my_img.jpg"); 
```

## Related Links
[urllib tutorial - RESTful requests in python with urllib](http://urllib3.readthedocs.io/en/latest/user-guide.html#response-content) including how to decode unicode and json response. 

[Google Search documentation - Using REST to Invoke the API](https://developers.google.com/custom-search/json-api/v1/using_rest)

[using webbrowser python package to display html result](http://programminghistorian.org/lessons/creating-and-viewing-html-files-with-python)

[Dive into Python - textbook](http://www.diveintopython3.net/table-of-contents.html#whats-new) (probably too deep. Usually better off just googling what is required..)
