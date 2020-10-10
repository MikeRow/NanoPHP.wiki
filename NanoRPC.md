Class for interfacing to Nano node RPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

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

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoRPC object
<pre>
Arguments:
(string) $protocol , default 'http' , 'http'/'https'
(string) $hostname , default 'localhost'
(int)    $port     , default 7076
(string) $url      , default null
(array)  $options  , default null   , format at https://www.php.net/manual/en/function.curl-setopt.php
</pre>

```php
$nanorpc = new MikeRow\Bandano\NanoRPC($protocol, $hostname, $port, $url, $options);
```

### setNanoApi()
> set Nano API version

> ℹ️ This setting is `1` by default

<pre>
Arguments:
(int) $nano_api_version , 1/2
</pre>

```php
$nanorpc->setNanoApi($nano_api_version);
```

### setNanoApiKey()
> set Nano API key

> ⚠️ Valid only for Nano API version `2`

<pre>
Arguments:
(string) $nano_api_key
</pre>

```php
$nanorpc->setNanoApiKey($nano_api_key);
```
		
<br/>
	
## Usage

### __call()
> method as action: [actions list](https://docs.nano.org/commands/rpc-protocol/)

<pre>
Arguments:
(array) $arguments
</pre>
<pre>
Return:
if error (bool)  false
if ok    (array) response
</pre>

Using Nano API version `1`

```php
$nanorpc->account_weight(['account' => $account]);
```

Using Nano API version `2`

```php
$nanorpc->AccountWeight(['account' => $account]);
```

<br/>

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