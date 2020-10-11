Class for building Nano blocks

Read detailed blocks documentation at https://docs.nano.org/integration-guides/the-basics/#blocks-specifications

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)

[**Usage**](#usage)

- [setPrev()](#setPrev)
- [autoPrev()](#autoPrev)
- [setWork()](#setWork)

<!-- -->

- [open()](#open)
- [receive()](#receive)
- [send()](#send)
- [change()](#change)

[**Properties**](#properties)

- [block](#block)
- [blockId](#blockid)

[**Examples**](#examples)

- [Build open block](#build-open-block)
- [Build receive block](#build-receive-block)
- [Build send block](#build-send-block)
- [Build change block](#build-change-block)

---

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoBlock object

<pre>
Arguments:
(string) owner private key
</pre>

```php
$nanoblock = new MikeRow\NanoPHP\NanoBlock('84F476FDD2A39EEBAD8EA472AF84606D28869B696CD4D099027A5DBC87B598A7');
```

---

## Usage

### setPrev()
> set previous block

> ⚠️ Previous block informations are required to build all block types, except for the open type

<pre>
Arguments:
(string) previous_block Id
 (array) previous_block    , format at https://docs.nano.org/integration-guides/the-basics/#block-format
</pre>

```php
$nanoblock->setPrev('30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890', $previous_block);
```

### autoPrev()
> automatically set previous block using the last built

> ℹ️ This setting is `false` by default

<pre>
Arguments:
(bool) automatic previous block
</pre>

```php
$nanoblock->autoPrev(true);
```

### setWork()
> set block work

> ℹ️ Work can also be added later by editing the returned block

<pre>
Arguments:
(string) work
</pre>

```php
$nanoblock->setWork('3d91e2a1126643bd');
```

### open()
> build open block
<pre>
Arguments:
(string) pairing block Id
(string) receiving raw amount
(string) representative
</pre>
<pre>
Return:
(array) built block , format at https://docs.nano.org/integration-guides/the-basics/#block-format
</pre>

```php
$nanoblock->open('30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890', '1000000000000000000000', 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw');
```

### receive()
> build receive block
<pre>
Arguments:
(string) pairing block Id
(string) receiving raw amount
(string) representative       , default setPrev() one
</pre>
<pre>
Return:
(array) built block , format at https://docs.nano.org/integration-guides/the-basics/#block-format
</pre>

```php
$nanoblock->receive('30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890', '1000000000000000000000');
```
Change representative
```php
$nanoblock->receive('30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890', '1000000000000000000000', 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw');
```

### send()
> build send block
<pre>
Arguments:
(string) destination
(string) sending raw amount
(string) representative     , default setPrev() one
</pre>
<pre>
Return:
(array) built block , format at https://docs.nano.org/integration-guides/the-basics/#block-format
</pre>

```php
$nanoblock->send('nano_1u9gooj6g11oamjychqem4e76hi3dfnktaansq6unhr1drr7x5paf77c39mg', '1000000000000000000000');
```
Change representative
```php
$nanoblock->send('nano_1u9gooj6g11oamjychqem4e76hi3dfnktaansq6unhr1drr7x5paf77c39mg', '1000000000000000000000', 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw');
```

### change()
> build change block
<pre>
Arguments:
(string) representative
</pre>
<pre>
Return:
(array) built block , format at https://docs.nano.org/integration-guides/the-basics/#block-format
</pre>

```php
$nanoblock->change('nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw');
```

---

## Properties

### block
> last built block
<pre>
Return:
(array) block , format at https://docs.nano.org/integration-guides/the-basics/#block-format
</pre>
```php
$nanoblock->block
```

### blockId
> last built block Id
<pre>
Return:
(string) block Id
</pre>
```php
$nanoblock->blockId
```

---

## Examples

#### Build open block

```php
// Owner data
$private_key = '84F476FDD2A39EEBAD8EA472AF84606D28869B696CD4D099027A5DBC87B598A7';
$public_key  = 'DE8442318443B0A3F6F5F5AA90F0223ACBC2766EC1382194DD44E000A591A9AE';
$account     = 'nano_3qn6aarraixinhuhdxfck5r46gpdrbu8xibr68cftj9114ks5cfgm78igtsc';

// Block data
$open_difficulty  = 'fffffe0000000000';
$pairing_block_id = '30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890';
$received_amount  = '1000000000000000000000000000000';
$representative   = 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw';

// Initialize NanoRPC (RPC, nano-work-server) and NanoBlock
$nanorpc   = new MikeRow\NanoPHP\NanoRPC('localhost', '7076');
$nanowork  = new MikeRow\NanoPHP\NanoRPC('localhost', '7080');
$nanoblock = new MikeRow\NanoPHP\NanoBlock($private_key);

// Generate work
$work = $nanowork->work_generate([
    'hash' => $public_key,
    'difficulty' => $open_difficulty
]);

// Build block
$nanoblock->setWork($work['work']);
$nanoblock->open($pairing_block_id, $received_amount, $representative);
```

#### Build receive block

```php
// Owner data
$private_key = '84F476FDD2A39EEBAD8EA472AF84606D28869B696CD4D099027A5DBC87B598A7';
$public_key  = 'DE8442318443B0A3F6F5F5AA90F0223ACBC2766EC1382194DD44E000A591A9AE';
$account     = 'nano_3qn6aarraixinhuhdxfck5r46gpdrbu8xibr68cftj9114ks5cfgm78igtsc';

// Block data
$receive_difficulty = 'fffffe0000000000';
$pairing_block_id   = '30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890';
$received_amount    = '1000000000000000000000000000000';
$representative     = 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw';

// Initialize NanoRPC (RPC, nano-work-server) and NanoBlock
$nanorpc   = new MikeRow\NanoPHP\NanoRPC('localhost', '7076');
$nanowork  = new MikeRow\NanoPHP\NanoRPC('localhost', '7080');
$nanoblock = new MikeRow\NanoPHP\NanoBlock($private_key);

// Get previous block data
$account_info = $nanorpc->account_info(['account' => $account]);
$block_info   = $nanorpc->block_info([
    'json_block' => true,
    'hash' => $account_info['frontier']
]);

// Generate work
$work = $nanowork->work_generate([
    'hash' => $account_info['frontier'],
    'difficulty' => $receive_difficulty
]);

// Build block
$nanoblock->setPrev($account_info['frontier'], $block_info['contents']);
$nanoblock->setWork($work['work']);
$nanoblock->receive($pairing_block_id, $received_amount, $representative);
```

#### Build send block

```php
// Owner data
$private_key = '84F476FDD2A39EEBAD8EA472AF84606D28869B696CD4D099027A5DBC87B598A7';
$public_key  = 'DE8442318443B0A3F6F5F5AA90F0223ACBC2766EC1382194DD44E000A591A9AE';
$account     = 'nano_3qn6aarraixinhuhdxfck5r46gpdrbu8xibr68cftj9114ks5cfgm78igtsc';

// Block data
$send_difficulty = 'fffffff800000000';
$destination     = 'nano_1u9gooj6g11oamjychqem4e76hi3dfnktaansq6unhr1drr7x5paf77c39mg';
$sending_amount  = '1000000000000000000000000000000';
$representative  = 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw';

// Initialize NanoRPC (RPC, nano-work-server) and NanoBlock
$nanorpc   = new MikeRow\NanoPHP\NanoRPC('localhost', '7076');
$nanowork  = new MikeRow\NanoPHP\NanoRPC('localhost', '7080');
$nanoblock = new MikeRow\NanoPHP\NanoBlock($private_key);

// Get previous block data
$account_info = $nanorpc->account_info(['account' => $account]);
$block_info   = $nanorpc->block_info([
    'json_block' => true,
    'hash' => $account_info['frontier']
]);

// Generate work
$work = $nanowork->work_generate([
    'hash' => $account_info['frontier'],
    'difficulty' => $send_difficulty
]);

// Build block
$nanoblock->setPrev($account_info['frontier'], $block_info['contents']);
$nanoblock->setWork($work['work']);
$nanoblock->send($destination, $sending_amount, $representative);
```

#### Build change block

```php
// Owner data
$private_key = '84F476FDD2A39EEBAD8EA472AF84606D28869B696CD4D099027A5DBC87B598A7';
$public_key  = 'DE8442318443B0A3F6F5F5AA90F0223ACBC2766EC1382194DD44E000A591A9AE';
$account     = 'nano_3qn6aarraixinhuhdxfck5r46gpdrbu8xibr68cftj9114ks5cfgm78igtsc';

// Block data
$change_difficulty = 'fffffff800000000';
$representative    = 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw';

// Initialize NanoRPC (RPC, nano-work-server) and NanoBlock
$nanorpc   = new MikeRow\NanoPHP\NanoRPC('localhost', '7076');
$nanowork  = new MikeRow\NanoPHP\NanoRPC('localhost', '7080');
$nanoblock = new MikeRow\NanoPHP\NanoBlock($private_key);

// Get previous block data
$account_info = $nanorpc->account_info(['account' => $account]);
$block_info   = $nanorpc->block_info([
    'json_block' => true,
    'hash' => $account_info['frontier']
]);

// Generate work
$work = $nanowork->work_generate([
    'hash' => $account_info['frontier'],
    'difficulty' => $change_difficulty
]);

// Build block
$nanoblock->setPrev($account_info['frontier'], $block_info['contents']);
$nanoblock->setWork($work['work']);
$nanoblock->change($representative);
```