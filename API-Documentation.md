SPICi PLUS API provides access to this tool without having to register an account.
For the time being available feature in the api is limited to only text data. Using this tool, you can upload your input graph either as a file or from web, choose from 7 different algorithms and get output graph in text.

1. [Usage](https://github.com/rasaleh19/SPICiPLUS/wiki/API-Documentation#usage)
   - [API endpoint](https://github.com/rasaleh19/SPICiPLUS/wiki/API-Documentation#api-endpoint)
   - [Parameters](https://github.com/rasaleh19/SPICiPLUS/wiki/API-Documentation#parmeters)
   - [Clustering algorithms](https://github.com/rasaleh19/SPICiPLUS/wiki/API-Documentation#clustering-algorithms)
2. [Example requests](https://github.com/rasaleh19/SPICiPLUS/wiki/API-Documentation#example-requests)
   - [cURL](https://github.com/rasaleh19/SPICiPLUS/wiki/API-Documentation#curl)
   - [Python](https://github.com/rasaleh19/SPICiPLUS/wiki/API-Documentation#python)
3. [Limitations](https://github.com/rasaleh19/SPICiPLUS/wiki/API-Documentation#limitations)
 


# Usage
To use this, you need to make a http post request with multipart/form-data. 

## API endpoint
`http://77.68.43.135/spiciplus/api.php`

## Parmeters
Following parameters are available and must be used to make a request. If a parameter is used with wrong value or a parameter is missing, you may get http 500 error. 

|Parameters| Description|Available values|
|---|---|---|
|data|File location in your pc or direct url link to your graph input file.|File location in local pc or URL|
|input_method|Decides whether to upload file from pc or web|file, url|
|cprogram|Choosing clustering methods|1,2,3,4,5,6,7|

## Clustering algorithms
There are 7 clustering algorithms to choose from.
|Algorithms|"cprogram" parameter value|
|---|---|
|spici 1|1|
|spici 2|2|
|spici 12|3|
|Cluster One|4|
|MGclus|5|
|WPNCA|6|
|spici|7|

# Example requests
## cURL
`$ curl -F 'data=@/C:/Users/abc/Desktop/input.txt' -F input_method=file -F cprogram=2 http://77.68.43.135/spiciplus/afteruploadapi.php`

**Explanation:** Here a post request is made where **input.txt** is input graph which resides in "C:/Users/abc/Desktop/input.txt", input method is selected as local file upload and clustering method is spici 2.

## Python

````import requests 
  
# api-endpoint 
URL = "http://77.68.43.135/spiciplus/afteruploadapi.php"
  
files = {'data': open('input.txt', 'rb')}
values = {'input_method': 'file', 'cprogram': '5'}

r = requests.post(URL, files=files, data=values)

data = r.text
print(data)
````
**Explanation:** We need requests library to make http requests from python. Here we have uploaded input.txt file which is in the same local directory as the python project, input method is selected as local file upload and clustering method is MGclus.

# Limitations
Right now our API is only capable of generating output graph in text format. Visual output (e.g: graph image), upload history, login and other features are not currently available for API users. 