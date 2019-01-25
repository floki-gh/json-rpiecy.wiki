## Api
### Methods
#### rpiecy.createRequest()
Accepts a set of arguments, and returns a [rpiecy.Request][rpiecy.Request] instance.  
Signatures: 
  * `rpiecy.createRequest(method, params?, id?)`
    * **method** - `string`
    * **params?** - `object | array`
    * **id?** - `string | number | null`
  
  * `rpiecy.createRequest(object)`
    * **object** - `object`
    * **object.method?** - `string`
    * **object.params?** - `object | array`
    * **object.id?** - `string | number | null`


#### rpiecy.createResponse()
Accepts a set of arguments, and returns a [rpiecy.Response][rpiecy.Response] instance.  
Signatures: 
  * `rpiecy.createResponse(id, result?, error?)`
    * **id** - `string | number`
    * **result?** - `string` 
      * result may be omitted if error is passed
    * **error?** - `rpiecy.Error` 
      * will be omitted if result is valid
      * required if no result passed
  * `rpiecy.createResponse(object)`
    * **object** - `object`

#### rpiecy.parse()
Parses a json string into a [Request][rpiecy.Request] a [Notification][rpiecy.Notification] a [Response][rpiecy.Response] or an [Error][rpiecy.Error].  
Signature:
  * `rpiecy.parse(str)` 

#### rpiecy.listen(callback)
Listens for requests on specified server/input, check [this][rpiecy.Comunication] for more info.  
By default it uses stdio for listening and outputing

Signature:
  * `rpiecy.listen(callback)` 


### Classes
#### rpiecy.Request
A rpc call is represented by a **Request** object.

Signature:
  * `rpiecy.Request(method, params?, id?)`
    * **method** - `string`
    * **params?** - `object | array`
    * **id?** - `string | number | null`
  
  * `rpiecy.Request(object)`
    * **object** - `object`
    * **object.method?** - `string`
    * **object.params?** - `object | array`
    * **object.id?** - `string | number | null`

Methods:
  * `.response(result: object): Response<result>` - creates a **Response** object for this request  
  * `.error(message: string, code: number, data?:any): Response<error>` - creates an **Response** with error for this request
  * `.error(error?: object): Response<error>` - overload for accepting an object as first argument
  * `.matches(method: string): boolean` - Check if request matches method
  * `.sendAndAwait(): Promise<Response>` - Sends a request to set output channel, and awaits the response

#### rpiecy.Notification
A Notification is a Request object without an "id" member. A Request object that is a Notification signifies the Client's lack of interest in the corresponding Response object, and as such no Response object needs to be returned to the client. The Server **MUST NOT** reply to a Notification, including those that are within a batch request.

#### rpiecy.Response
When a rpc call is made, the Server **MUST** reply with a **Response**, except for in the case of Notifications. 

Signature:
  * `rpiecy.Response(id, result?, error?)`
    * **id** - `string | number`
    * **result?** - `string` 
      * result may be omitted if error is passed
    * **error?** - `rpiecy.Error` 
      * will be omitted if result is valid
      * required if no result passed
  * `rpiecy.Response(object)`
    * **object** - `object`
    * **object.result?** - `object | array`
    * **object.error?** - `object | array`
    * **object.id?** - `string | number | null`

#### rpiecy.RpcError
When a rpc call encounters an error, the Response Object **MUST** contain the **error** member with a value that is a **RpcError**:

Signature:
  * `rpiecy.RpcError(message, code, data?)`
    * **message** - `string`
    * **code** - `number`
    * **data** - `object | array`
  * `rpiecy.RpcError(object)`
    * **object** - `object`
    * **object.message** - `string`
    * **object.code** - `number`
    * **object.data?** - `object | array`

Static Constants:
  * `Error.INTERNAL_ERROR` = **-32603**
  * `Error.INVALID_PARAMS` = **-32602**
  * `Error.METHOD_NOT_FOUND` = **-32601**
  * `Error.INVALID_REQUEST` = **-32600**
  * `Error.PARSE_ERROR` = **-32700**
  * `Error.TIMED_OUT` = **-32001**

[objects]: docs/specifications.md#list-of-objects
[comunication]: docs/specifications.md#comunication
[createRequest]: docs/api.md#rpiecy.createRequest
[createResponse]: docs/api.md#rpiecy.createResponse
[rpiecy.Request]: docs/api.md#rpiecy.Request
[rpiecy.Response]: docs/api.md#rpiecy.Response
[rpiecy.Notification]: docs/api.md#rpiecy.Notification
[rpiecy.Error]: docs/api.md#rpiecy.Error
[rpiecy.Comunication]: docs/api.md#rpiecy.Comunication