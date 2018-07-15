# \\[Lollipop](https://github.com/jabernardo/lollipop-php)\HTTP

These page will show you on how-to use ```\Lollipop\HTTP``` 

## Route

### Configure [.htaccess](http://www.htaccess-guide.com/)
Please use below code as the default for your ```.htaccess```
Or see [LMVC](http://github.com/jabernardo/lmvc) for routing using 
[Lollipop](https://github.com/jabernardo/lollipop-php)

```apache
# Enable running of scripts
AddHandler cgi-script .pl .cgi
Options +ExecCGI +FollowSymLinks

# Disable Indexing of Directories
Options -Indexes

# Enable RewriteEngine
RewriteEngine on

# Enable page access 
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d

# Redirect all pages to index
RewriteRule ^(.*)$/? index.php [L]
```

### Writing your index file
As you've seen in default ```.htaccess``` file, all request we'll be summitted
to ```index.php``` so we'll be setting it up to handle requests.

```php
<?php

require_once('/path/to/lollipop/autoload.php');

use \Lollipop\HTTP\Router;

Router::all('/', function($req, $res) {
    return $res->set('Hello World!');
});

```

### Routing
Lollipop's Routing system is very simple

```php
<?php
[
   'path'       => '/',
   'method'     => ['GET', 'POST'],
   'callback'   => 'Controller.index', // or function
   'cache_time' => 1440, // in minutes
   'middlewares' => [
        function(\Lollipop\HTTP\Request $req, \Lollipop\HTTP\Response $res, Callable $next) {
            $res = $next($req, $res);
            return $res;
        }
   ]
]
```

#### serve($route) ```:void```

Serve a method for a specific request.
Also you could use our pre-defined methods.

```php
<?php

use \Lollipop\HTTP\Router;

Router::all('/', function() {
    return 'Hello World!';
});

```
> If you want to use specific request method for routing you can change `all` with
`get`, `post`, `put`, `delete` or define a new one using `Router::serve`

```php
<?php

// get, post, put or delete
Router::get('/get', function() {
    return 'GET'; 
});

Router::serve([
    'path' => 'sample',
    'method' => 'GET',
    'callback' => function($req, $res) {
        return $res->set('This is a sample');
    }
]);

// Multiple request
Router::serve([
    'path' => 'sample',
    'method' => ['GET', 'POST'],
    'callback' => function($req, $res) {
        return $res->set('This is a sample');
    }
]);

// Middlewares
Router::serve([
    'path' => 'sample',
    'method' => ['GET', 'POST'],
    'callback' => function($req, $res) {
        $new_content = $res->get(true) . 'This is a sample';
        return $res->set($new_content);
    },
    'middlewares' => [
        'TestMiddleware',
        'Namespace\\TestMiddleware2',
        function(\Lollipop\HTTP\Request $req, \Lollipop\HTTP\Response $res, Callable $next) {
            $res = $next($req, $res);
            return $res;
        }
    ],
]);

class TestMiddleware
{
    function __invoke (\Lollipop\HTTP\Request $req, \Lollipop\HTTP\Response $res, Callable $next) {
        $res = $next($req, $res);
        
        return $res;
    }
}

```

### Parameters
Getting beautified URL parameters

```php
<?php

use \Lollipop\HTTP\Router;


Router::get('/search/{search}', function($username) {
   // @todo Insert code here 
});

Router::get('/profile/{key:pattern}', function($username) {
   // @todo Insert code here 
});


```


### Setting the headers

```php
<?php

use \Lollipop\HTTP\Router;

Router::all('/', function($req, $res) {
    $res->header('Content-Disposition: attachment; filename="name.json"');
    
    return $res->set(['name' => 'John Aldrich Bernardo']);
});


```

### Router-Level Middlewares
You could also add router-level middleware in your application

```php
<?php

use \Lollipop\HTTP\Router;
use \Lollipop\HTTP\Request;
use \Lollipop\HTTP\Response;

Router::addMiddleware(function(Request $req, Response $res, Callable next) {
    // Before
    $res = $next($req, $res);
    // After
    return $res;
});

```

## Response

**Creating a new Response**

`Lollipop\HTTP\Route` uses `\Lollipop\HTTP\Response` for dispatching results from callback.
For example.

```php
<?php

\Lollipop\HTTP\Router::get('/', function() {
    return 'Hello World!';
});

```

Router will deploy an Response object containing output from callback.
Also you could also return a new Response object from a Route

```php
<?php

\Lollipop\Router::get('/', function() {
    return (new Response([1, 2, 3]))
                ->compress();
});

```

### get() ```:mixed```

Get Response content.

### compress($enabled = true) ```:object```

Enable gzip compression for response.

> Returns Response instance

### set($data) ```:object```

Like in construct. This will set the content for Response.

> Returns Response instance

### header($headers) ```:object```

Add header for response.

Parameters:

- ```$headers``` - ```string|array``` Headers to be added

> Returns Response instance


### cookie($cookies) ```:object```

Add cookie for response.

Parameters:

- ```$cookies``` - ```array``` Cookie to be added


### getHeaders() ```:array```

Get Response headers set in ```Response::header```


### getCookies() ```:array```

Get Response cookies set in ```Response::cookie```


### render() ```:void```

Apply HTTP headers and print-out response content.


## Request

### input($name, $val = null) ```:mixed```
Get input data. `$val` is used as default value if input wasn't existing.

```php
<?php

\Lollipop\HTTP\Router::all('/submit', function(\Lollipop\HTTP\Request $req, \Lollipop\HTTP\Response $res) {
    // Would be `null` if name wasn't found on
    // received inputs
    $name = $req->input('name');
});

```

### inputs(array $names, $val = null) ```:array```
Get inputs data. `$val` is used as default value if input wasn't existing.

```php
<?php

\Lollipop\HTTP\Router::all('/submit', function(\Lollipop\HTTP\Request $req, \Lollipop\HTTP\Response $res) {
    // Would be `null` if name wasn't found on
    // received inputs
    $data = $req->inputs(['name', 'age']);
});

```

### query($name, $val = null) ```:mixed```
Get query string from url. `$val` is used as default value if input wasn't existing.

```php
<?php

\Lollipop\HTTP\Router::all('/submit', function(\Lollipop\HTTP\Request $req, \Lollipop\HTTP\Response $res) {
    // Would be `null` if name wasn't found on
    // received inputs
    $name = $req->query('category');
});

```

### queries(array $names, $default = null) ```:array```
Get queries string from url. `$val` is used as default value if input wasn't existing.

```php
<?php

\Lollipop\HTTP\Router::all('/submit', function(\Lollipop\HTTP\Request $req, \Lollipop\HTTP\Response $res) {
    // Would be `null` if name wasn't found on
    // received inputs
    $name = $req->queries(['category', 'page']);
});

```

### only(array $names, $default = null) ```:mixed```
Get inputs. `$val` is used as default value if input wasn't existing.

```php
<?php

\Lollipop\HTTP\Router::all('/submit', function(\Lollipop\HTTP\Request $req, \Lollipop\HTTP\Response $res) {
    // Would be `null` if name wasn't found on
    // received inputs
    $name = $req->only(['name']);
});

```

### except(array $name) ```:array```
Get inputs except given.

```php
<?php

\Lollipop\HTTP\Router::all('/submit', function(\Lollipop\HTTP\Request $req, \Lollipop\HTTP\Response $res) {
    $name = $req->except(['name']);
});

```

### all() ```:array```
Returns all request variables

### has($name) ```:bool```
Check if input has been received.

### hasInput($name) ```:bool```
Alias `has`.

### hasInputs(array $names) ```:bool```
Check if inputs has been received.

### hasQuery($name) ```:bool```
Check if query string exists.

### hasQueries(array $names) ```:bool```
Check if query params exists.

### method() ```:string```
Returns active HTTP request method.

### isMethod($method) ```:bool```
Check if method is active.

### url($component = -1) ```:string```
Get request URL

#### Params
- `$component` ```:int``` URL parse_url component

### header($header) ```:mixed```
Get header.

### headers() ```:array```
Get all request headers.

### cookie($name) ```:string```
Get request cookie.

### cookies() ```:array```
Get all request cookies.

## File Uploads
Upload quickly.

```php
<?php

// Multiple uploads also supported
$req->file('post_image')->store('/path/to/upload');

```


### send(array $options) ```:mixed```
Simple cURL wrapper with Caching feature

#### Configurations:
```php
<?php

$config = [
    // Request configurations
    "request": [
            // Auto convert JSON to Object (enabled by default)
            "json" => true, // or false
            "cache" => [
                "enable" => true, // or false
                "time" => 1440 // 24 hours (in minutes)
            ]
        ]
]

```
> Make sure to set `localdb` for cookie storage
> and `cache` for caching features

Creating a simple request

```php
<?php

$req = \Lollipop\HTTP\Request();

$response = $req->send([
        'url' => 'https://hacker-news.firebaseio.com/v0/item/8863.json?print=pretty'
    ]);

```

Profiling request

```php
<?php

$req = \Lollipop\HTTP\Request();

$response = $req->send([
        'profile' => true,
        'url' => 'https://hacker-news.firebaseio.com/v0/item/8863.json?print=pretty'
    ]);

```
These will return

```json

{
    "url": "https://hacker-news.firebaseio.com/v0/item/8863.json?print=pretty",
    "headers": [ ],
    "time": 0.6267831326,
    "status": 200,
    "payload": "...",
    "cache": true
}

```

More options...

```php
<?php

$req = \Lollipop\HTTP\Request();

$response = $req->send([
        'profile' => true, // Profiling results (disabled by default)
        'url' => 'https://hacker-news.firebaseio.com/v0/item/8863.json?print=pretty',
        'cache' => true, // Cache toggle override
        'auth' => [ // Auth
            'user' => 'username',
            'pwd' => 'your_password'
        ],
        'headers' => [
            'lollipop-gzip: true' // you request headers
        ],
        'timeout' => 0, // Request timeout
        'follow' => true, // Follow URL redirections
        'max-redirections' => 5, // Max redirections for following URL
        'return-headers' => false, // Include headers in return
        'no-body' => false, // Return no-body
        'user-agent' => '...', // Wanted user-agent
        'referrer' => '...', // Set HTTP_REFERRER
        'method' => 'PUT', // Custom request method
        'parameters' => [ // Post parameters
                'key' => 'value'
            ],
        'cookie-jar' => 'file_location', //  Cookie jar
        'cookie-file' => 'file_location', // Cookie file
    ]);

```

## Cookie

### set($key, $value, $path = '/', $expiration = 2592000) ```:void```
Create or update a cookie

```php
<?php

use \Lollipop\HTTP\Cookie;

Cookie::set('session_id', rand());

```

### get($key) ```:mixed```
Get value of cookie

```php
<?php

use \Lollipop\HTTP\Cookie;

echo Cookie::get('session_id');

```

### exists($key) ```:bool```
Check if cookie exists

### drop($key, $path = '/') ```:void```
Remove cookie

## URL 

### base($url = '', $cacheBuster = false) ```:string```
Get base url.

```php
<?php

use \Lollipop\HTTP\URL;

echo URL::base(); // http://www.domain.com
echo URL::base('static/css/style.css'); // http://www.domain.com/static/css/style.css
echo URL::base('static/css/style.css', true); // http://www.domain.com/static/css/style.css?1.0

```

### here() ```:string```
Alias request URI

### alive($url) ```:bool```
Is URL alive?

### reload() ```:void```
Page reload

### redirect($uri) ```:void```
Redirect page to a specific URI
