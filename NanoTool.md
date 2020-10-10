Class for node-independent Nano functions

## Index

[**Configuration**](#configuration)

[**Usage**](#usage)

- [RAWS](#RAWS)
- [PREAMBLE_HEX](#PREAMBLE_HEX)
- [EMPTY32_HEX](#EMPTY32_HEX)
- [HARDENED](#HARDENED)

<!-- -->

- [den2raw()](#den2raw)
- [raw2den()](#raw2den)
- [den2den()](#den2den)

<!-- -->

- [account2public()](#account2public)
- [public2account()](#public2account)
- [private2public()](#private2public)
- [string2burn()](#string2burn)

<!-- -->

- [keys()](#keys)
- [seed2keys()](#seed2keys)
- [mnem2hex()](#mnem2hex)
- [hex2mnem()](#hex2mnem)
- [mnem2mseed()](#mnem2mseed)
- [mseed2keys()](#mseed2keys)

<!-- -->

- [hashHexs()](#hashHexs)

<!-- -->

- [sign()](#sign)
- [validSign()](#validSign)

<!-- -->

- [mult2diff()](#mult2diff)
- [diff2mult()](#diff2mult)
- [work()](#work)
- [validWork()](#validWork)

[**Examples**](#examples)

- [Nano/Natrium: hexadecimal seed to accounts](#nanonatrium-hexadecimal-seed-to-accounts)
- [Nano/Natrium seed: hexadecimal to mnemonic](#nanonatrium-seed-hexadecimal-to-mnemonic)
- [Nano/Natrium seed: mnemonic to hexadecimal](#nanonatrium-seed-mnemonic-to-hexadecimal)
- [Ledger/Magnum: mnemonic seed to accounts](#ledgermagnum-mnemonic-seed-to-accounts)

---

## Configuration

```php
require 'path/to/vendor/autoload.php';
```
```php
use MikeRow\NanoPHP\NanoTool;
```

---

## Usage

### RAWS
> array containing raw value for each denomination
<pre>
Return:
[
    'unano' =>                '1000000000000000000'
    'mnano' =>             '1000000000000000000000'
    'nano'  =>          '1000000000000000000000000'
    'knano' =>       '1000000000000000000000000000'
    'Mnano' =>    '1000000000000000000000000000000'
    'NANO'  =>    '1000000000000000000000000000000'
    'Gnano' => '1000000000000000000000000000000000'
];
</pre>

```php
NanoTool::RAWS;
```

### PREAMBLE_HEX
> hexadecimal string representing 32 byte 0x06
<pre>
Return:
'0000000000000000000000000000000000000000000000000000000000000006'
</pre>

```php
NanoTool::PREAMBLE_HEX;
```

### EMPTY32_HEX
> hexadecimal string representing 32 byte 0x00
<pre>
Return:
'0000000000000000000000000000000000000000000000000000000000000000'
</pre>

```php
NanoTool::EMPTY32_HEX;
```

### HARDENED
> integer representing 0x80000000
<pre>
Return:
0x80000000
</pre>

```php
NanoTool::HARDENED;
```

### den2raw()
> convert denomination amount to raw amount
<pre>
Arguments:
(float/string) $denomination_amount
(string)       $denomination
</pre>
<pre>
Return:
(string) raw amount
</pre>

```php
NanoTool::den2raw($denomination_amount, $denomination);
```

### raw2den()
> convert raw amount to denomination amount
<pre>
Arguments:
(string) $raw_amount
(string) $denomination
</pre>
<pre>
Return:
(string) denomination amount
</pre>

```php
NanoTool::raw2den($raw_amount, $denomination);
```

### den2den()
> convert denomination amount from source to target
<pre>
Arguments:
(float/string) $denomination_source_amount
(string)       $denomination_source
(string)       $denomination_target
</pre>
<pre>
Return:
(string) target denomination amount
</pre>

```php
NanoTool::den2den($denomination_source_amount, $denomination_source, $denomination_target);
```

### account2public()
> get public key from account / validate account

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

<pre>
Arguments:
(string) $account
(bool)   $get_public_key , default true
</pre>
<pre>
Return:
if wrong (bool)            false
if ok    (bool/hex_string) true / public key
</pre>

```php
NanoTool::account2public($account);
```
Get `true` if valid account
```php
NanoTool::account2public($account, false);
```

### public2account()
> get account from public key

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

<pre>
Arguments:
(hex_string) $public_key
</pre>
<pre>
Return:
(string) account
</pre>

```php
NanoTool::public2account($public_key);
```

### private2public()
> get public key from private key
<pre>
Arguments:
(hex_string) $private_key
</pre>
<pre>
Return:
(hex_string) public key
</pre>

```php
NanoTool::private2public($private_key);
```

### string2burn()
> get burning account from string

> ⚠️ Funds sent to burning account are not recoverable

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

> ℹ️ String is limited to 51 characters

<pre>
Arguments:
(string) $string                          , format at https://en.wikipedia.org/wiki/Base32#z-base-32
(string) $leading_character , default '1' , '1'/'3'
(string) $filling_character , default '1' , format at https://en.wikipedia.org/wiki/Base32#z-base-32
</pre>
<pre>
Return:
(string) burning account
</pre>

```php
NanoTool::string2burn($string);
```
Specifying leading character and filling character
```php
NanoTool::string2burn($string, $leading_character, $filling_character);
```

### keys()
> get private key, public key, account

> ℹ️ Blake2b derivation is used (Nano default)

<pre>
Arguments:
(bool) $get_account , default false
</pre>
<pre>
Return:
[
    (hex_string) private key
    (hex_string) public key
    (string)     account
]
</pre>

```php
NanoTool::keys();
```

Get account

```php
NanoTool::keys(true);
```

### seed2keys()
> get private key, public key, account from seed

> ℹ️ Blake2b derivation is used (Nano default)

<pre>
Arguments:
(hex_string) $seed
(int)        $index       , default 0
(bool)       $get_account , default false
</pre>
<pre>
Return:
[
    (hex_string) private key
    (hex_string) public key
    (string)     account
]
</pre>

```php
NanoTool::seed2keys($seed, $index);
```

Get account

```php
NanoTool::seed2keys($seed, $index, true);
```

### mnem2hex()
> get 16/20/24/28/32 byte hexadecimal string from 12/15/18/21/24 mnemonic words

> ℹ️ BIP39 derivation is used

<pre>
Arguments:
(array) $mnemonic
</pre>
<pre>
Return:
(hex_string) hexadecimal
</pre>

```php
NanoTool::mnem2hex($mnemonic);
```

### hex2mnem()
> get 12/15/18/21/24 mnemonic words from 16/20/24/28/32 byte hexadecimal string

> ℹ️ BIP39 derivation is used

<pre>
Arguments:
(hex_string) $hexadecimal
</pre>
<pre>
Return:
(array) mnemonic words
</pre>

```php
NanoTool::hex2mnem($hexadecimal);
```

### mnem2mseed()
> get master seed from mnemonic words

> ℹ️ BIP39/44 derivation is used

<pre>
Arguments:
(array)  $mnemonic
(string) $passphrase , default ''
</pre>
<pre>
Return:
(hex_string) master seed
</pre>

```php
NanoTool::mnem2mseed($mnemonic, $passphrase);
```

### mseed2keys()
> get private key, public key, account from master seed

> ℹ️ BIP39/44 derivation is used

<pre>
Arguments:
(hex_string) $master_seed
(int)        $index       , default 0
(bool)       $get_account , default false
</pre>
<pre>
Return:
[
    (hex_string) private key
    (hex_string) public key
    (string)     account
]
</pre>

```php
NanoTool::mseed2keys($master_seed, $index);
```

Get account

```php
NanoTool::mseed2keys($master_seed, $index, true);
```

### hashHexs()
> hash array of hexadecimals using Blake2b
<pre>
Arguments:
(hex_array) $hex_array
</pre>
<pre>
Return:
(hex_string) hash
</pre>

```php
NanoTool::hashHexs($hex_array);
```

### sign()
> sign message
<pre>
Arguments:
(hex_string) $message
(hex_string) $private_key
</pre>
<pre>
Return:
(hex_string) signature
</pre>

```php
NanoTool::sign($message, $private_key);
```

### validSign()
> validate signature
<pre>
Arguments:
(hex_string) $message
(hex_string) $signature
(string)     $account
</pre>
<pre>
Return:
if wrong (bool)   false
if ok    (string) $message
</pre>

```php
NanoTool::validSign($message, $signature, $account);
```

### mult2diff()
> get difficulty from multiplier
<pre>
Arguments:
(hex_string) $difficulty
(float)      $multiplier
</pre>
<pre>
Return:
(hex_string) multiplied difficulty
</pre>

```php
NanoTool::mult2diff($difficulty, $multiplier);
```


### diff2mult()
> get multiplier from difficulties
<pre>
Arguments:
(hex_string) $base_difficulty
(hex_string) $difficulty
</pre>
<pre>
Return:
(float) multiplier
</pre>

```php
NanoTool::diff2mult($base_difficulty, $difficulty);
```

### work()
> generate work

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

> ℹ️ Use one of these tools for best performances (recommended)
> - [nanocurrency/nano-work-server](https://github.com/nanocurrency/nano-work-server)
> - [nanocurrency/nano-pow-server](https://github.com/nanocurrency/nano-pow-server)

<pre>
Arguments:
(hex_string) $hash
(hex_string) $difficulty
</pre>
<pre>
Return:
(hex_string) work
</pre>

```php
NanoTool::work($hash, $difficulty);
```

### validWork()
> validate work
<pre>
Arguments:
(hex_string) $hash
(hex_string) $difficulty
(hex_string) $work
</pre>
<pre>
Return:
if wrong (bool) false
if ok    (bool) true
</pre>

```php
NanoTool::validWork($hash, $difficulty, $work);
```

---

## Examples

#### Nano/Natrium: hexadecimal seed to accounts

```php
// Hexadecimal seed
$hex = '59B1E39BB400D59B9EFD1C263DE634448751D0CAB90665E6894EB391CE158853';

// Get first private key, public key, account
$account0 = NanoTool::seed2keys($hex, 0, true);

// Get second private key, public key, account
$account1 = NanoTool::seed2keys($hex, 1, true); 
```

#### Nano/Natrium seed: hexadecimal to mnemonic

```php
// Hexadecimal seed
$hex = '59B1E39BB400D59B9EFD1C263DE634448751D0CAB90665E6894EB391CE158853';

// Get mnemonic seed
$mnem = NanoTool::hex2mnem($hex); 
```

#### Nano/Natrium seed: mnemonic to hexadecimal

```php
// Mnemonic seed
$mnem = [
    'fluid',
    'monitor',
    'tragic',
    'gym',
    'ask',
    'soccer',
    'know',
    'phone',
    'change',
    'upset',
    'minimum',
    'math',
    'insect',
    'trick',
    'cliff',
    'camp',
    'grass',
    'crowd',
    'father',
    'grunt',
    'brother',
    'approve',
    'candy',
    'glass'
];

// Get hexadecimal seed
$hex = NanoTool::mnem2hex($mnem); 
```

#### Ledger/Magnum: mnemonic seed to accounts

```php
// Mnemonic seed
$mnem = [
    'fluid',
    'monitor',
    'tragic',
    'gym',
    'ask',
    'soccer',
    'know',
    'phone',
    'change',
    'upset',
    'minimum',
    'math',
    'insect',
    'trick',
    'cliff',
    'camp',
    'grass',
    'crowd',
    'father',
    'grunt',
    'brother',
    'approve',
    'candy',
    'glass'
];

// Get master seed using a blank passhprase
$mseed = NanoTool::mnem2mseed($mnem, '');

// Get first private key, public key, account
$account0 = NanoTool::mseed2keys($mseed, 0, true);

// Get second private key, public key, account
$account1 = NanoTool::mseed2keys($mseed, 1, true);
```