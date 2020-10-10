Class for interfacing to Nano node WebSocket

Read detailed WebSocket documentation at https://docs.nano.org/integration-guides/websockets/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [open()](#open)
- [close()](#close)

[**Usage**](#usage)

- [subscribe()](#subscribe)
- [update()](#update)
- [unsubscribe()](#unsubscribe)
- [keepalive()](#keepalive)
- [listen()](#listen)

---

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoWS object
<pre>
Arguments:
(string) $protocol , default 'ws' , 'ws'/'wss'
(string) $hostname , default 'localhost'
(int)    $port     , default 7078
(string) $url      , default null
(array)  $options  , default null
</pre>
<pre>
$options
[
    (float) $timeout       , default 5
    (int)   $fragment_size , default 4096
    (array) $context       , default null , format at https://www.php.net/manual/en/context.php
    (array) $headers       , default null
]
</pre>
```php
$nanows = new MikeRow\NanoPHP\NanoWS($protocol, $hostname, $port, $url, $options);
```

### open()
> open WebSocket connection
<pre>
Return:
if error (bool) false
if ok    (bool) true
</pre>
```php
$nanows->open($timeout, $fragment_size, $context, $headers);
```

### close()
> close WebSocket connection
```php
$nanows->close();
```
		
<br/>
	
## Usage

### subscribe()
> subscribe to topic
<pre>
Arguments:
(string) $topic
(array)  $options , default null
(bool)   $ack     , default false
</pre>
<pre>
Return:
(int) request Id
</pre>
```php
$nanows->subscribe($topic, $options, $ack);
```

### update()
> update topic
<pre>
Arguments:
(string) $topic
(array)  $options
(bool)   $ack     , default false
</pre>
<pre>
Return:
(int) request Id
</pre>
```php
$nanows->update($topic, $options, $ack);
```

### unsubscribe()
> unsubscribe to topic
<pre>
Arguments:
(string) $topic
(bool)   $ack   , default false
</pre>
<pre>
Return:
(int) request Id
</pre>
```php
$nanows->unsubscribe($topic, $ack);
```

### keepalive()
> keepalive
<pre>
Return:
(int) request Id
</pre>
```php
$nanows->keepalive();
```

### listen()
> listen to WebSocket
<pre>
Return:
(array) response
</pre>
```php
$nanows->listen();
```