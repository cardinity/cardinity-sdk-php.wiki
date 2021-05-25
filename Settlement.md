## Settlement

class [Settlement](Settlement)
extends [ResultObject](ResultObject)<br>

[Settlement](Settlement) object contains all relevant information about a settlement. API method Settlement\Create() will generate a settlement obj.

Settlement is used to complete a transaction that his been authorized but not settled.

#### Properties
| Name          | Modifier & Type | Description   |
| ------------- | --------------- | ------------- |
| id  | private string | Unique ID of payment |
| amount | private float | Amount charged |
| currency | private string | Three letter [ISO](https://www.xe.com/iso4217.php) currency code |
| created | private string | Payment creation time as defined in [RFC 3339](https://datatracker.ietf.org/doc/html/rfc3339#section-5.6) Section 5.6. UTC timezone. |
| type | private string | Can be either "authorization" or "purchase" |
| live | private boolean | True if payment made in live mode. False if test mode. |
| parentId | private string | ID of parent payment|
| status | private string | Can be either "approved" or "declined" |
| error | private string | Returned only if status is declined. Provide human readable information on cause of fail. |
| orderId | private string | Must be between 2 and 50 character. Provided by merchant. |
| description | private string | Maximum 255 characters |

***

#### Methods
| Name          | Return Type   | Description   |
| ------------- | ------------- | ------------- |
| getId() | public string | Returns payment ID |
| getAmount() | public double | Returns Amount |
| getCurrency() | public double | Returns currency of payment |
| getCreated() | public string | Gets created date of payment |
| getType() | public string | Gets type of payment |
| getLive() | public boolean | Return true if payment is live. False if test |
| getSettle() | public boolean | True purchase, False authorization |
| getParentId() | public string | Get ID of parent [Payment](Payment) |
| getStatus() | public string | Return status of payment. (Can be either "pending" , "approved" or "declined" ) |
| getError() | public string | Human readable error if any |
| getOrderId() | public string |  |
| getDescription() | public string |  |
| isApproved() | public boolean | Return true if payment approved |
| isDeclined() | public boolean | Return true if payment rejected |


#### Example

Settle a authorized payment.
```PHP
<?php

use Cardinity\Client;
use Cardinity\Method\Settlement;

$client = Client::create([
    'consumerKey' => 'YOUR_CONSUMER_KEY',
    'consumerSecret' => 'YOUR_CONSUMER_SECRET',
]);

$method = new Settlement\Create(
    $payment->getId(),
    10.00,
    'my description'
);
/** @type Cardinity\Method\Settlement\Settlement */
$result = $client->call($method);

?>
```

Getting a existing Settlement

```PHP
<?php

use Cardinity\Client;
use Cardinity\Method\Settlement;

$client = Client::create([
    'consumerKey' => 'YOUR_CONSUMER_KEY',
    'consumerSecret' => 'YOUR_CONSUMER_SECRET',
]);

$method = new Settlement\Get(
    $payment->getId(),
    $settlement->getId()
);
/** @type Cardinity\Method\Settlement\Settlement */
$settlement = $client->call($method);

?>
```


Getting All settlements

```PHP
<?php

use Cardinity\Client;
use Cardinity\Method\Settlement;

$client = Client::create([
    'consumerKey' => 'YOUR_CONSUMER_KEY',
    'consumerSecret' => 'YOUR_CONSUMER_SECRET',
]);

$method = new Settlement\GetAll(
    $payment->getId()
);
$result = $client->call($method);
/** @type Cardinity\Method\Settlement\Settlement */
$settlement = $result[0];

?>
```
