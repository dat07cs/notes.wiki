# Python Development Guide

## 1. Python version
Garena uses Python 2.7.x (x64). We provide a set of common library under the python_common project.

## 2. Code editors
There is no restriction on the code editors you may use, though some are definitely more helpful than others.
* PyCharm (recommended)
* Sublime Text: Recommended packages: Anaconda, SublimeREPL, Djaneiro
* Atom: Recommended packages: autocomplete-python, python-tools
* Visual Studio Code
* Vim, Emacs
* Notepad: Really, go ahead if you want to.

## 3. Coding Style
* Follow [PEP 8 -- Style Guide for Python Code](http://legacy.python.org/dev/peps/pep-0008/), can also refer to [Google Python Style Guide](http://google.github.io/styleguide/pyguide.html). But use 1 `Tab` instead of spaces per indentation level. Tabs are the preferred indentation method. Below are the reasons why we choose the tab instead of spaces:
    * Tab is a character specifically meant for indentation.
    * Allow mistakes to be more noticeable.
    * Consistent. Tabs are only used for indentation. It's annoying to micromanage to spaces. But with tabs, it is impossible to half-indent something. If using spaces, when you copy code from some website that used 2 spaces into your 4-space indented file, you have to deal with misalignment.
    * More productive. Why type 4 spaces when you can hit 1 tab. And tabs take less time to navigate code by keyboard.
    * Take less size than multiple spaces, more space than a space.
    * Tend to work better in IDEs. The advocates of spaces may emphasize that spaces are more consistent when displaying, while the width of tabs may be different depending on the environment. But the IDEs can handle this well. Tabs are more customizable, you can specify in the options of the editor how wide they are (separation of data and presentation). Usually, we configure the tabs displayed as 4 spaces width.
    * The aligning will be kept when commenting out code block by inserting comment characters at the beginning of a line.
    * Even for aligning and comments, tabs still work better.
* Learn [Python Performance Tips](https://wiki.python.org/moin/PythonSpeed/PerformanceTips)
* All classes need to be inherited from `object`.
* Never use `eval`.
* For website or server, don't use `print` in production code, use `log` instead
* Use `import xxx` or `from xxx import yyy` instead of `from xxx import *` to import logic module. `import *` is only allowed for basic modules.
* To get an optional value from `dict`, you may use `dict.get()`.

> get(key[, default]): Return the value for key if key is in the dictionary, else default. If default is not given, it defaults to None, so that this method never raises a KeyError.

* It is suggested to use [list-comprehensions](https://docs.python.org/2/tutorial/datastructures.html#list-comprehensions) instead of `filter` or `map` for better performance and readability.
* If an `if` block contains a return statement, the `else` block becomes unnecessary. Its contents can be placed outside of the block. It is suggested to put the special cases in `if` block and return, then handle the normal case outside the block. This will improve the code readability and reduce the indentation level.

```python
# YES
if not ok:
    return None
...
return data

# NO
if ok:
    ...
    return data
else:
    return None
```

## 4. Library
* Use [requests](http://docs.python-requests.org/en/master/) instead of `urllib` / `urllib2` / `httplib` / `httplib2` to perform HTTP request, since they can not handle HTTPS properly.
* It is suggested to use [Garena python_common](https://git.ved.com.vn/Foody/python_common) library in project.

## 5. Thread Safety
For a program running in multi-threading or coroutine (e.g. `gevent`) environment, it must be thread-safe. Here are some notes of ensuring thread safety with `python_common` library.
* For any object that kept in global scope or shared across threads / coroutines, need to consider the thread safety.
* If your program is running in `gevent` environment, you should ensure that `gevent` monkey patch run before import any module from `python_common`. Please note that after monkey patch, the thread related APIs in python are replaced by `gevent` APIs.
* You can use `client_pool` to maintain connection pool. You need to read the comment before using them.
    * `ClientPool` will create clients when necessary. If the size is `None`, it will create clients without limit.
    * `ThreadLocalClient` will create and maintain a client for every thread / coroutine. You should make sure that your program will reuse the thread / coroutine when using this.
    * You should use `client_pool` for following classes in python_common if you want to share the client across threads / coroutines.
        * ftpclient.FtpClient
        * gapiservice.GApiServiceClient
        * gds_client.GdsRedisClient
        * gds_client.GdsKafkaClient
        * gppclient.GppClient
        * gtcpclient.GTcpClient
        * gtlsclient.GTlsClient
        * gwebservice.GWebServiceClient
        * gxx_router_client.GxxRouterClient
        * kafka_client.KafkaConsumer
        * kafka_client.KafkaProducer
        * mssqlclient.MssqlClient
        * mysqlclient.MysqlClient
        * pns.PushNotificationService
        * sftpclient.SFtpClient
        * udp_client.UdpClient

* The following modules are thread safe.
    * Django models / cache: they will maintain a client for every thread / coroutine. You should make sure that your program will reuse the thread / coroutine when using them.
    * `gdpclient.GdpQuery`: It will maintain a client pool. You can specify pool size by `config['count']` when call `init_gdp_client_manager`
    * ` requests` / `requests.Session`
* The following modules are not thread-safe.
    *  socket
    *  MySQLdb
* `cache` module in `python_common` are thread safe.
    * It will maintain a client for every thread / coroutine. The cache client got from `get_cache` is for current thread / coroutine only. You should not cache the client outside a function.
    * You should make sure that your program will reuse the thread / coroutine when using this module.
    * The functions in `cache` module are thread safe.
* `datacache` module is not thread-safe, the `_load_data` may include some IO operations, and cause context switch. In most case, it is should be harmless, but you still need to read the source code and consider this when using this module.
* For other modules in `python_common` library, you can consider they are thread safe.