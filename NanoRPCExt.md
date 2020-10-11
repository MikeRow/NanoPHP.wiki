Additional functions for NanoRPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

> ⚠️ NanoRPCExt works only with Nano API version `1`

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)

[**Usage**](#usage)

- [__call()](#__call)
- [wallet_sweep()](#wallet_sweep)
- [wallet_send()](#wallet_send)
- [wallet_weight()](#wallet_weight)

[**Properties**](#properties)

- [response](#response)
- [responseRaw](#responseraw)
- [status](#status)
- [error](#error)

---

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoRPCExt object
<pre>
Arguments:
(string) protocol , default 'http'      , 'http'/'https'
(string) hostname , default 'localhost'
   (int) port     , default 7076
(string) url      , default null
 (array) options  , default null        , format at https://www.php.net/manual/en/function.curl-setopt.php
</pre>

```php
$nanorpcext = new MikeRow\NanoPHP\NanoRPCExt('http', 'localhost', 7076);
```

---

## Usage

### __call()
> https://github.com/MikeRow/NanoPHP/wiki/NanoRPC#__call

### wallet_sweep()
> send all funds from wallet to destination
<pre>
Arguments:
[
    'wallet'      => (string) wallet Id
    'destination' => (string) destination
    'sort'        => (string) sort        , default 'list' , 'desc'/'asc'/'list'
]
</pre>
<pre>
Return:
[
    'balances' =>
    [
        (string) source account =>
        [
            'block'  => (string) source block Id
            'amount' => (string) sent raw amount
        ]
        ...
    ]
]
</pre>

```php
$nanorpcext->wallet_sweep(['wallet' => '30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890', 'destination' => 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw', 'sort' => 'desc']);
```

### wallet_send()
> send amount from wallet to destination
<pre>
Arguments:
[
    'wallet'      => (string) wallet Id
    'destination' => (string) destination
    'amount'      => (string) sending raw amount
    'sort'        => (string) sort               , default 'list' , 'desc'/'asc'/'list'
]
</pre>
<pre>
Return:
[
    'balances' =>
    [
        (string) source account =>
        [
            'block'  => (string) source block Id
            'amount' => (string) sent raw amount
        ]
        ...
    ]
]
</pre>

```php
$nanorpcext->wallet_send(['wallet' => '30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890', 'destination' => 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw', 'amount' => '1000000000000000000000', 'sort' => 'desc']);
```

### wallet_weight()
> get weight of wallet and of every its accounts
<pre>
Arguments:
[
    'wallet' => (string) wallet Id
    'sort'   => (string) sort      , default 'list' , 'desc'/'asc'/'list'
]
</pre>
<pre>
Return:
[
    'weight'  => (string) wallet weight
    'weights' =>
    [
        (string) wallet account => (string) wallet account weight
        ...
    ]
]
</pre>

```php
$nanorpcext->wallet_weight(['wallet' => '30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890', 'sort' => 'desc']);
```

---

## Properties

### response
> https://github.com/MikeRow/NanoPHP/wiki/NanoRPC#response

### responseRaw
> https://github.com/MikeRow/NanoPHP/wiki/NanoRPC#responseraw

### status
> https://github.com/MikeRow/NanoPHP/wiki/NanoRPC#status

### error
> https://github.com/MikeRow/NanoPHP/wiki/NanoRPC#error