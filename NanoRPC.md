Class for interfacing to Nano node RPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setNanoApi()](#setnanoapi)
- [setNanoApiKey()](#setnanoapikey)

[**Usage**](#usage)

- [__call()](#__call)

[**Properties**](#properties)

- [response](#response)
- [responseRaw](#responseraw)
- [responseType](#responsetype)
- [responseTime](#responsetime)
- [status](#status)
- [error](#error)
- [errorCode](#errorcode)

---

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoRPC object
<pre>
Arguments:
(string) protocol , default 'http'      , 'http'/'https'
(string) hostname , default 'localhost'
   (int) port     , default 7076
(string) url      , default null
 (array) options  , default null        , format at https://www.php.net/manual/en/function.curl-setopt.php
</pre>

```php
$nanorpc = new MikeRow\NanoPHP\NanoRPC('http', 'localhost', 7076);
```

### setNanoApi()
> set Nano API version

> ℹ️ This setting is `1` by default

<pre>
Arguments:
(int) Nano API version , 1/2
</pre>

```php
$nanorpc->setNanoApi(2);
```

### setNanoApiKey()
> set Nano API key

> ⚠️ Valid only for Nano API version `2`

<pre>
Arguments:
(string) Nano API key
</pre>

```php
$nanorpc->setNanoApiKey('sKD62gVbakBcDuf');
```
		
---
	
## Usage

### __call()
> method as action: [actions list](https://docs.nano.org/commands/rpc-protocol/)

<pre>
Arguments:
(array) $arguments
</pre>
<pre>
Return:
if error  (bool) false
if ok    (array) response
</pre>

If set Nano API version `1`

```php
$nanorpc->account_weight(['account' => 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw']);
```

If set Nano API version `2`

```php
$nanorpc->AccountWeight(['account' => 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw']);
```

---

## Properties

### response
> last response
<pre>
Return:
(array) response
</pre>
```php
$nanorpc->response
```

### responseRaw
> last raw response
<pre>
Return:
(string) raw response
</pre>
```php
$nanorpc->responseRaw
```

### responseType
> last response message type

> ⚠️ Available only for Nano API version `2`

<pre>
Return:
(string) response type
</pre>
```php
$nanorpc->responseType
```

### responseTime
> last response timestamp (ms)

> ⚠️ Available only for Nano API version `2`

<pre>
Return:
(int) timestamp
</pre>
```php
$nanorpc->responseTime
```

### status
> last HTTP status code
<pre>
Return:
(int) HTTP status
</pre>
```php
$nanorpc->status
```

### error
> last node/cURL error
<pre>
Return:
(string) error
</pre>
```php
$nanorpc->error
```

### errorCode
> last node error code

> ⚠️ Available only for Nano API version `2`

<pre>
Return:
(int) error code
</pre>
```php
$nanorpc->errorCode
```