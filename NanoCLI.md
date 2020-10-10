Class for interfacing to Nano node CLI

Read detailed CLI documentation at https://docs.nano.org/commands/command-line-interface/

<br/>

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

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoCLI object
<pre>
Arguments:
(string) $path_to_app , default '/home/nano/nano_node'
</pre>

```php
$nanocli = new MikeRow\NanoPHP\NanoCLI($path_to_app);
```

---

<br/>

## Usage

### __call()
> method as command: [commands list](https://docs.nano.org/commands/command-line-interface/)
<pre>
Arguments:
(array) $arguments
</pre>
<pre>
Return:
if error (bool)  false
if ok    (array) response
</pre>
	
```php
$nanocli->account_key(['account' => $account]);
```

---

<br/>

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