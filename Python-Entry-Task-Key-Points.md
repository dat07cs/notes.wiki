# Python Entry Task Key Points

## Project

#### Project Organization
- Modularity is key.
- Different aspects of the project should be kept in different modules. For the Entry Task, you may have different modules (or even Django apps!) like this:
	- User
	- Session
	- Events
- An example of a project organization is as follows (This is just a rough guide, it depends on the project)

```sh
whitedog/
├── deploy/	# deploy configure and scripts
│   ├── nginx	#nginx configurations
│   │   └── nginx.conf
│   ├── start.sh
│   └── ...
├── commonlib/	# library shared by this project
│   ├── constant.py	# constants and enumerations
│   ├── models.py	# databse models
│   └── ...
├── admin/	# admin site
│   ├── templates/	# html templates
│   ├── views/	# views module
│   │   └── ...
│   ├── __init__.py
│   ├── urls.py
│   ├── wsgi.py
│   └── settings.py	# configurations
├── api/	# api for frontend
│   ├── views/	# views 
│   │   └── api.py
│   ├── urls.py
│   ├── wsgi.py
│   └── settings.py	# configurations
├── manage.py	# python package requirements
├── requirements.txt	# python package requirements
└── .gitignore	# Git ignore config
```

- Please keep configurable constants, magic numbers and magic strings in constants files (per module).
- The deploy scripts, nginx configurations, database creation script should be included in the project.

#### Git
- You should not commit unnecessary files to git, such as test files, log files, compiled files, personal project configuration, etc. You may use '.gitignore' file.
- The commit messages should be meaningful.

#### Logging
- Logging is very important when developing an application. It will help debug and troubleshoot.
- Logs should be split into different categories, e.g debug. data, info, warning, error logs. For log format, you can refer to our [Development Guide - Log](https://git.garena.com/garenalabs/labs_dev/wikis/log_guide).
- Logs should be separated into different files for different levels.
- Disable debug logs when running the application in live environment.
- You should not use `print` in your program.

## Database

#### Database Design
- Check our [Database Design Guide](https://git.ved.com.vn/EntryTask/General/wikis/database-design-guide), here are some highlights.
	- Naming convention.
	- INT should be unsigned if negative values are not required.
	- Time data should always be stored as UNSIGNED INT timestamps to reduce overhead and time zone complications.
	- `utf8mb4_unicode_ci` should be default collation of table to support multilanguage in Unicode (utf8mb4 encoding).
- Database tables should not be created by Django command.

#### Database Index
- Indexes must be set up on columns to be queried based on business logic.
- Read about [database index](https://en.wikipedia.org/wiki/Database_index).
- You need to understand [how MySQL index works](https://www.percona.com/files/presentations/percona-live/london-2011/PLUK2011-b-tree-indexes-and-innodb.pdf), so you can decide the correct index to speed up your query.
- Add proper database indexes to improve the performance. You can design composite indexes to cover multiple business logic uses, whenever applicable.
- Use indexes sparingly as they lead to INSERT slowdowns.

#### Django Models
- The name of Django model class should be same as table name, but in `CapitalizedWords`.
- Django models should generally only be used as an ORM without specialized configurations.
- Do not use model operations (`filter`, `exclude`, `get`, etc) directly in application logic; wrap them in a database module and expose the module's functions to application logic.
- Avoid `.exists()` if the queryset is to be evaluated and used after that, to save a database call.
- Cache data of commonly used static database tables.

#### Cache
- Here is an [introduction](http://highscalability.com/bunch-great-strategies-using-memcached-and-mysql-better-together) explained how to cache DB data in Memcache.
- Read about [Django’s cache framework](https://docs.djangoproject.com/en/1.9/topics/cache/#memcached). You can choose [memcached](https://memcached.org/), [redis](http://redis.io/) or even [local memory](https://docs.djangoproject.com/en/1.9/topics/cache/#local-memory-caching).
- If you use Memcache properly to cache data from the database, you can limit the number of queries to the database, which will reduce the system disk IO, provide fast responding and allow your system to serve more simultaneous users than it otherwise would.
- "There are only two hard things in Computer Science: cache invalidation and naming things" (Phil Karlton). Yes, he is right. When using cache, you need to ensure that the cache changes when any of the data they are caching changes. One simple way is to invalidate (or better yet updating) your cache when you do any writes to the database, but this is usually quite tricky to actually support, particularly when you update database data in different applications. 

## Django Server

#### API Design
- Keep the input and output formats as consistent as possible.
- API URLs should be clean and segmented meaningfully. There are 2 different styles of API definition, both are OK, but it needs to be consistent in the project.
	- RPC
		- All parameter should put in url query string or POST body, e.g. `/object/action?id=xxx`
		- Only `GET` and `POST` methods are allowed.
	- RESTful
		- Object id can be put in URL, e.g. `/object/:id/action`
		- Use HTTP verbs to specify the [type of action](http://www.restapitutorial.com/lessons/httpmethods.html), if there is no ambiguity. e.g. there exist multiple actions a user can perform on an event, such as *like*, *participate* and *comment*. In this case, they should have their own URIs with different HTTP verbs to specify whether to create a relationship or to destroy it.
- The output of all APIs should always be a JSON object. Don't return JSON array as the outmost layer.
- The output of all APIs should have a standardized error format.
	- e.g. For a JSON response, if there is an error, return `{'error': <your_error_string>}` or similar.
	- For server error, HTTP status code 5xx may be used without a return body.

#### Data
- You can use HTTP form data as input data format.
	- Use `django.forms.Form` to assist in stripping the input off security vulnerabilities (SQL injection, remote script execution), and as a means of defining form data structure.
	- The HTTP form data is encoded by [url encoding] (http://www.url-encode-decode.com/), which will be decoded by Django automatically. The data in `HttpRequest.GET` or `HttpRequest.POST` are already decoded to Unicode string.
	- The data need to be URL encoded in web frontend to support special characters and multilanguage, this may be automatically done by the browser or JavaScript AJAX library. Please note this when directly concatenate a string to generate URL by JavaScript.
- You may also choose JSON as input data format.
	- [JSON Schema](http://json-schema.org/) may be used to validated JSON data.
	- You should use `json.dumps` to generate JSON string from `dict`. Don't use python string format to generate JSON string manually, which will not escape the quote in the string, and may create invalid JSON string. 
- Use a decorator to abstract the form reading for cleanliness.

#### View Functions
- Do not put complex logic in the view functions; instead, delegate them to the respective modules.

#### Session
- There are many ways to implement session ([Client Side vs Server Side Session](http://phillbarber.blogspot.sg/2014/02/client-side-vs-server-side-session.html)).
- A simple and safe way to implement session is to save session ID in a cookie, and save session data in Memcache in the server.
- When a user logged in, you should generate a random session ID and save it in the cookie. Do not directly save the username or raw password inside the cookie.
- For each request, you should fetch session data by the session ID in the cookie to check whether the session is valid. Process the request only when there is a valid session.
- To make sure session ID is unique and can not be predicted, you may concatenate and encrypt user id, timestamp, random number to generate a session id.
- Session data can either be stored in the cache, the database, or both. Cache is generally recommended for faster access.
- A proper expiration time needs to be set for session cookie and data. For each user request, if the session will expire soon, should be extended automatically.
- Decorators / middleware may be used to check session on every request. Decorators allow finer control in cases where not every request requires session data.

#### File Upload
- User-generated-content (e.g., the avatars) should never be stored in code path (assets/...). There are security concerns and file management issues on this. Also, they may get destroyed when the code is redeployed.
- Do not use the filename passed from clients which may cause [directory traversal attack](https://en.wikipedia.org/wiki/Character_encodings_in_HTML). And filename should never include anything entered by users (for example username). It should be always hashed or sanitized first.
- If you need to use the filename extension passed from clients, there should be a whitelist of filename extension which allowed to be uploaded.
- Use multilayer sharding to decide which file goes into which directory. The Linux file system may get slow if there are too many files in one directory. A best practice is to ensure there are not more than 10000 files in one directory. For example, you can create 100 directories, and apply modulus to the file ID to decide where to store the file, or you can put a file in directories based on uploaded time.
- User-generated content should be served statically (see *Static Files* below).

#### I18N and L10N
- I18N and L10N stand for [internationalization and localization](https://en.wikipedia.org/wiki/Internationalization_and_localization). There are many client-side or server-side i18n libraries that can be used to ensure that your application is catered to different regions.
- i18n does not just refer to translation of text into different languages. There are other things to consider, such as currency, date/time formats, even displaying characters from right to left.
- If possible, do i18n in client side.

#### Process
- You can run your Django application multiprocessing mode to increase the utilization ratio of the server. This enables the server to support a large number of requests at a time.
- Compare to multithreading, you don't need to consider thread synchronization in multiprocessing mode, but it will use more memory.

## Python

#### Coding Style
- Read our [Python Development Guide](https://git.ved.com.vn/Foody/Foody/wikis/python-development-guide)
- Proper line break to differentiate between different sections of a `function`.
- When you copy code from the internet, make sure to convert the code to follow our coding style as well. Remember to use tabs instead of spaces as indent when copying code as well.

#### Tips
- Prevent using `from xxx import *` to import logic module.
- To get an optional value from `dict`, you may use [dict.get()](https://docs.python.org/2/library/stdtypes.html#dict.get).

> get(key[, default]): Return the value for key if key is in the dictionary, else default. If default is not given, it defaults to None, so that this method never raises a KeyError.

- It is suggested to use [list-comprehensions](https://docs.python.org/2/tutorial/datastructures.html#list-comprehensions) instead of `filter` or `map` for better performance and readability.

## Nginx

#### Logging
- Logging for nginx should be configured per application as well.

#### Static Files
- Static files should be hosted via Nginx instead of through the Django application server. The static files include HTML, js, CSS, images, uploaded files, etc.

#### HTTP Cache
- nginx can be configured to return HTTP responses with HTTP cache headers. These cache headers can inform the client browser about what files and data it can cache. This will help to reduce the number of requests to the server for static files.
- You may read [HTTP caching](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching?hl=en).

## Security

#### Check Every Input
- Just don't trust any input from clients or even from trusted partner servers (request and response). Every input needs to be checked from the type, the format to the range limit, etc.
- You should make sure your server will not raise uncaught exceptions or hacked for any input.

#### HTTPS
- Use [HTTPS](https://en.wikipedia.org/wiki/HTTPS) for whole website.
- It encrypts all packets and makes sure user password and session id cannot be captured.


#### Authentication
- Even if you use HTTPS, you should not directly post raw password to server. Otherwise the password may be written in nginx or application log, or may be captured in server to server insecure communication.
- An example of a secure authentication flow:

> In account db, save `salt` and `password_hash`.	
> salt = random_string(), randomly generate for every user.	
> password_hash = sha(sha(password) - salt)	
> 1. client -> server	
> 		uid	
> 2. server -> client	
> 		salt	
> 		verify_code: random string generated for every session	
> 3. client -> server	
> 		encrypted_password = AES(data=sha(raw_password), key=sha(sha(sha(password) - salt) - verify_code))	
> 4. server -> client	
>		session_id

- You should save password_hash with salt in the database.
- Check session for every request before processing.

#### Middle Man Attack
- Always consider how to prevent [middle man attack](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) when you design the server architecture and protocol. This is the main reason for using HTTPS.

#### XSS
- Read about [XSS](https://en.wikipedia.org/wiki/Cross-site_scripting).
- Ensure properly HTML-encoded variables in HTML template when rendering. [Html encoding](https://en.wikipedia.org/wiki/Character_encodings_in_HTML) is used to make sure that the content is displayed properly in the browser as text, instead of being rendered as HTML.
- Django will encode all data rendered in templates by default. For the value you already encoded in your application or you make sure it is safe, you can add `safe` filter to skip the HTML encode. 
- For data rendered as JavaScript string or object (JSON data), you should use `escapejs` filter in templates.
- You don't need to save HTML encoded data in DB.

#### CSRF
- Read about [CSRF](https://en.wikipedia.org/wiki/Cross-site_request_forgery)
- You can use `CsrfViewMiddleware` to prevent CSRF.
- For some operations that no need CSRF protection, you can add `csrf_exempt` decorator to the view function.
- It is suggested to read the source code to understand how the middleware works.

#### Directory Traversal Attack
- Read about [Directory Traversal Attack](https://en.wikipedia.org/wiki/Directory_traversal_attack).
- Don't directly use any string that comes from clients as part of file name.
- Make sure nginx is configured properly such that the user can not get content of files outside static directory (e.g. `/etc/passwd`) or source files.

#### SQL Injection
- Read about [SQL injection](https://en.wikipedia.org/wiki/SQL_injection).
- Django models already escape string values in SQL query properly. But if you use raw query or directly use `MySQLdb` library, you should use the format method provided by library instead of python string format to generate SQL.

```python
cursor.execute("INSERT INTO tab (v1,v2) VALUES (%s, %s)", (v1, v2))	# YES
cursor.execute("INSERT INTO tab (v1,v2) VALUES (%s, %s)" % (v1, v2)) # NO
```

## Robustness

- Make sure that application will not return HTTP 500 for uncaught exceptions in your application. For any user input, or error result return by API, you should process properly, or write a log and return an error code or HTTP 500 explicitly.

## Performance

#### Performance Analysis and Optimization
- You should always do performance analysis to find out the bottleneck before trying to optimize the performance of your application.
- There are 4 key factors of system performance.
	- CPU
	- Memory
	- Disk IO
	- Network IO
- You should learn some Linux commands to check the load of these factors, such as `top`, `ps`, `iostat`, `dstat`, `iftop`, etc.
- When doing a performance test, you need to check the utilization of all key factors. The highest one may be the performance bottleneck of your application.
- Usually, the performance bottleneck is disk IO, try to reduce the file read / write.
- You should at least record the RPS and CPU utilization in your test result.

## Knowledge

Hope you have learned following knowledge through this entry task.

- Python
- Django
- Web Development
- HTTP Protocol
- Web Session
- Database
- Cache
- Security
- Robustness
- Performance Analysis and Optimization

## Appendix

Here are some articles you may read.
- [What technical details should a programmer of a web application consider before making the site public?](http://programmers.stackexchange.com/questions/46716/what-technical-details-should-a-programmer-of-a-web-application-consider-before)
- [How the web works: HTTP and CGI explained](http://www.garshol.priv.no/download/text/http-tut.html)
- [How Browsers Work: Behind the scenes of modern web browsers](http://www.html5rocks.com/en/tutorials/internals/howbrowserswork/)