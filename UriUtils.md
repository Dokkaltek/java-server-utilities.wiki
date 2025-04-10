## Get parts of a URI or URL

``` java
String url = "https://localhost:8080/some/path?and=a&query=too#alsoafragment";

// Get the protocol (https)
String protocol = UriUtils.getProtocol(url);

// Get the host (localhost)
String host = UriUtils.getHost(url);

// Get the port (8080)
String port = UriUtils.getPort(url);

// Get the path (/some/path)
String path = UriUtils.getPath(url);

// Get the query (and=a&query=too)
String query = UriUtils.getQuery(url);

// Get the query parameters as a map
Map<String, WrapperList<String>> queryParameters = UriUtils.getQueryParams(url);

// Get the fragment
String fragment = UriUtils.getFragment(url);
```

<br>

## Set parts of a URI or URL

These setters can set parts of the url even if the url didn't have them before, but it can also update the values it did have before.
The main restriction would be the port, which requires a domain at least on the existing url.

``` java
String url = "https://localhost:8080/some/path?and=a&query=too#alsoafragment";

// Set the protocol (ftp://localhost:8080/some/path?and=a&query=too#alsoafragment)
String ftpUrl = UriUtils.setProtocol(url, "ftp");

// Set the host (https://github.com:8080/some/path?and=a&query=too#alsoafragment)
String githubUrl = UriUtils.setHost(url, "github.com");

// Set the port (https://localhost:80/some/path?and=a&query=too#alsoafragment)
String portUrl = UriUtils.setHost(url, 80);

// Set the path (https://localhost:8080/new/path?and=a&query=too#alsoafragment)
String pathUrl = UriUtils.setHost(url, "/new/path");

// Set the query (https://localhost:8080/some/path?some=param#alsoafragment)
String queryUrl = UriUtils.setQuery(url, "?some=param");

// Set a single value query map (https://localhost:8080/some/path?some=param&goes=here&sample#alsoafragment)
Map<String, String> queryParamsMap = new HashMap<>();
queryParamsMap.put("some", "param");
queryParamsMap.put("goes", "here");
queryParamsMap.put("sample", null);
String queryParamsUrl = UriUtils.setQueryParams(url, queryParamsMap);

// Set a multivalue query map (https://localhost:8080/some/path?some=param&some=param2&goes=here&sample#alsoafragment
Map<String, List<String>> multiValueQueryMap = new HashMap<>();
multiValueQueryMap.put("some", WrapperList.of("param", "param2"));
multiValueQueryMap.put("goes", WrapperList.of("goes", "here"));
multiValueQueryMap.put("sample", Collections.emptyMap());
String queryMultiValuesParamsUrl = UriUtils.setMultiValueQueryParams(url, multiValueQueryMap);

// Set the fragment (https://localhost:8080/some/path?and=a&query=too#test)
String fragmentUrl = UriUtils.setFragment(url, "test");
```

<br>

## Add query params

You can add extra query params instead of replacing the ones that were already on the uri or url.

``` java
String plainUrl = "https://localhost:8080/some/path?some=param#aFragment";

// This would result in "https://localhost:8080/some/path?some=param&new=param#aFragment"
String newParamUrl = UriUtils.addQueryParam(plainUrl, "new", "param");

// You can also use a single-value map
Map<String, String> singleParamsMap = new HashMap<>();
singleParamsMap.put("new", "value");
String singleValueParam = UriUtils.addQueryParams(plainUrl, singleParamsMap);

// You can also add multivalues to the param, so it shows 
// "https://localhost:8080/some/path?some=param&new=value1&new=value2#aFragment"
List<String> paramValues = List.of("value1", "value2");
String multiValueParam = UriUtils.addMultiValueQueryParam(plainUrl, "new", paramValues);

// You can pass multiple parameters with a map so it shows
// "https://localhost:8080/some/path?some=param&new=value1&new=value2&other=param#aFragment"
Map<String, List<String>> paramsMap = new HashMap<>();
paramsMap.put("new", paramValues);
paramsMap.put("other", List.of("param"));
String multiValueParam = UriUtils.addMultiValueQueryParams(plainUrl, paramsMap);
```

<br>

## Update query params

``` java
String url = "https://localhost:8080/some/path?some=param#aFragment";

// This would result in "https://localhost:8080/some/path?some=newValue#aFragment"
String updatedQueryUrl = UriUtils.updateQueryParam(url, "some", "newValue");
```

<br>

## Delete query params

``` java
String url = "https://localhost:8080/some/path?some=param&another=param#aFragment";

// This would result in "https://localhost:8080/some/path?another=param#aFragment"
String removedParamUrl = UriUtils.removeQueryParam(url, "some");
```

<br>

## Remove parts of a URI or URL

``` java
String url = "https://localhost:8080/some/path?some=param#aFragment";

// Results in "localhost:8080/some/path?some=param#aFragment";
String urlWithoutProtocol = UriUtils.removeProtocol(url);

// Results in "/some/path?some=param#aFragment";
String urlWithoutHost = UriUtils.removeHost(url);

// Results in "https://localhost/some/path?some=param#aFragment";
String urlWithoutPort = UriUtils.removePort(url);

// Results in "https://localhost:8080?some=param#aFragment";
String urlWithoutPath = UriUtils.removePath(url);

// Results in "https://localhost:8080/some/path#aFragment";
String urlWithoutQuery = UriUtils.removeQuery(url);

// Results in "https://localhost:8080/some/path?some=param";
String urlWithoutFragment = UriUtils.removeFragment(url);
```

<br>

## Sanitize paths

``` java
String path = "some/path/"

// This would ensure the path starts with a slash, returning "/some/path/"
path = UriUtils.sanitizePathStart(path);

// This would ensure the path doesn't end with a slash, returning "/some/path"
UriUtils.sanitizePathEnd(path);
```

<br>

## Join paths

This makes sure to join uri parts correctly. You can join as many parts as you want, as far as the first part used in this method is the base part.

``` java
String urlStart = "https://localhost:8080/";
String urlPath = "/some/path/";

// This would return "https://localhost:8080/some/path"
String fullUrl = UriUtils.joinUriPaths(urlStart, urlPath);
```