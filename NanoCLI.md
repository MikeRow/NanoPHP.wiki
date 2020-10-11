Class for interfacing to Nano node CLI

Read detailed CLI documentation at https://docs.nano.org/commands/command-line-interface/

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)

[**Usage**](#usage)

- [__call()](#__call)

[**Properties**](#properties)

- [response](#response)
- [status](#status)
- [error](#error)

---

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoCLI object
<pre>
Arguments:
(string) path to app , default '/home/nano/nano_node'
</pre>

```php
$nanocli = new MikeRow\NanoPHP\NanoCLI('/home/nano/nano_node');
```

---

## Usage

### __call()
> method as command: [commands list](https://docs.nano.org/commands/command-line-interface/)
<pre>
Arguments:
(array) arguments
</pre>
<pre>
Return:
if error  (bool) false
if ok    (array) response
</pre>
	
```php
$nanocli->account_key(['account' => 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw']);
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
$nanocli->response
```

### status
> last program exit code
<pre>
Return:
(int) program exit code
</pre>
```php
$nanocli->status
```

### error
> last error
<pre>
Return:
(string) error
</pre>
```php
$nanocli->error
```