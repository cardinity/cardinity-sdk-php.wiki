## ResultObject

abstract class [ResultObject](ResultObject)
implements ResultObjectInterface<br>


#### Methods
| Name          | Return Type    | Description   |
| ------------- | -------------- | ------------- |
| getErrors() | public array | Returns status of request and error |
| serialize(boolean toJson=true) | public array/object | Serializes result object to json object |
| unserialize(string json) | public void | Loads json values into object |
