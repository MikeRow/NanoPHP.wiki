Class for interfacing to Nano node IPC

Read detailed IPC documentation at https://docs.nano.org/integration-guides/ipc-integration/

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setNanoEncoding()](#setnanoencoding)
- [setNanoApiKey()](#setnanoapikey)

[**Usage**](#usage)

- [open()](#open)
- [close()](#close)
- [__call()](#__call)

[**Properties**](#properties)

- [response](#response)
- [responseRaw](#responseraw)
- [responseType](#responsetype)
- [responseTime](#responsetime)
- [error](#error)
- [errorCode](#errorcode)

---

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoIPC object

<pre>
Arguments:
(string) transport type , 'unix'/'tcp'
(array)  parameters     , default null
(array)  options        , default null
</pre>
If set transport type `'unix'`
<pre>
parameters:
[
    (string) path to socket , default '/tmp/nano'
]

options:
[
    'timeout' => (float) timeout , default 15
    'flags'   =>   (int) flags   , default STREAM_CLIENT_CONNECT , format at https://www.php.net/manual/en/function.stream-socket-client.php
    'context' => (array) context , default null                  , format at https://www.php.net/manual/en/context.php
]
</pre>
```php
$nanoipc = new MikeRow\NanoPHP\NanoIPC('unix', $parameters, $options);
```
If set transport type `'tcp'`
<pre>
parameters:
[
    (string) hostname , default 'localhost'
    (int)    port     , default 7077
]

options:
[
    'timeout' => (float) timeout , default 15
    'flags'   =>   (int) flags   , default STREAM_CLIENT_CONNECT , format at https://www.php.net/manual/en/function.stream-socket-client.php
    'context' => (array) context , default null                  , format at https://www.php.net/manual/en/context.php
]
</pre>
```php
$nanoipc = new MikeRow\NanoPHP\NanoIPC('tcp', $parameters, $options);
```

### setNanoEncoding()
> set Nano encoding

> ℹ️ This setting is `2` by default

<pre>
Arguments:
(int) Nano encoding, 1/2/3/4
</pre>

```php
$nanoipc->setNanoEncoding(3);
```

### setNanoApiKey()
> set Nano API key

> ⚠️ Valid only for Nano encoding `3` `4`

<pre>
Arguments:
(string) Nano API key
</pre>

```php
$nanoipc->setNanoApiKey('sKD62gVbakBcDuf');
```

---
	
## Usage

### open()
> open transport connection
<pre>
Return:
if error (bool) false
if ok    (bool) true
</pre>
```php
$nanoipc->open();
```

### close()
> close transport connection
```php
$nanoipc->close();
```

### __call()
> method as action: [actions list](https://docs.nano.org/commands/rpc-protocol/)

<pre>
Arguments:
(array) arguments
</pre>
<pre>
Return:
if error  (bool) false
if ok    (array) response
</pre>

If set Nano encoding `3` `4`

```php
$nanoipc->AccountWeight(['account' => 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw']);
```

If set Nano encoding `1` `2`

```php
$nanoipc->account_weight(['account' => 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw']);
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
$nanoipc->response
```

### responseRaw
> last raw response
<pre>
Return:
(string) raw response
</pre>
```php
$nanoipc->responseRaw
```

### responseType
> last response message type

> ⚠️ Available only for Nano encoding `3` `4`

<pre>
Return:
(string) response type
</pre>
```php
$nanoipc->responseType
```

### responseTime
> last response timestamp (ms)

> ⚠️ Available only for Nano encoding `3` `4`

<pre>
Return:
(int) timestamp
</pre>
```php
$nanoipc->responseTime
```

### error
> last node/socket error
<pre>
Return:
(string) error
</pre>
```php
$nanoipc->error
```

### errorCode
> last node error code

> ⚠️ Available only for Nano encoding `3` `4`

<pre>
Return:
(int) error code
</pre>
```php
$nanoipc->errorCode
```