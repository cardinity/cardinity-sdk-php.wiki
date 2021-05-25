## PaymentInstrumentInterface

interface [PaymentInstrumentInterface](PaymentInstrumentInterface)<br/>

class [PaymentInstrumentCard](PaymentInstrumentCard) extends [ResultObject](ResultObject) implements [PaymentInstrumentInterface](PaymentInstrumentInterface)<br/>

#### Methods
| Name          | Return Type    | Description   |
| ------------- | -------------- | ------------- |
| getCardBrand() | public string | Returns brand of the cc |
| getPan() | public string | When creating a payment merchant provide full card number. However while retrieving an existing payments only last 4 digits are returned.|
| getExpYear() | public string | Returns exp year of the cc |
| getExpMonth() | public string | Returns exp month of the cc |
| getHolder() | public string | Returns Holder full name of the cc |

<br/>


class [PaymentInstrumentRecurring](PaymentInstrumentRecurring) extends [ResultObject](ResultObject) implements [PaymentInstrumentInterface](PaymentInstrumentInterface)<br/>

#### Methods
| Name          | Return Type    | Description   |
| ------------- | -------------- | ------------- |
| getPaymentId() | public string | Returns payment id this instrument used |
