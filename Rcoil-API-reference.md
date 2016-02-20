## Classes

<dl>
<dt><a href="#ConsoleLogger">ConsoleLogger</a></dt>
<dd></dd>
<dt><a href="#ExecutionContext">ExecutionContext</a></dt>
<dd></dd>
<dt><a href="#ExecutionDirector">ExecutionDirector</a></dt>
<dd></dd>
<dt><a href="#RequestPlayer">RequestPlayer</a></dt>
<dd></dd>
<dt><a href="#RequestGroupPlayer">RequestGroupPlayer</a></dt>
<dd></dd>
<dt><a href="#Rcoil">Rcoil</a></dt>
<dd></dd>
<dt><a href="#Request">Request</a></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#treeWalkerCallback">treeWalkerCallback</a> : <code>function</code></dt>
<dd><p>the process function needs to return an object with 2 properties: 
a boolean to tell the walker to return and a value to return.</p>
</dd>
<dt><a href="#inputCallback">inputCallback</a> : <code>function</code></dt>
<dd><p>the input function generates and returns request bodies for the coil&#39;s requests.
The callback is triggered by the RequestPlayer before it starts each request. When
starting an HTTP request the input callback is triggered with the ExecutionContext
and the generated http.ClientRequest object. When invoking a Lambda function the
callback simply receives the context.</p>
</dd>
</dl>

<a name="ConsoleLogger"></a>
## ConsoleLogger
**Kind**: global class  

* [ConsoleLogger](#ConsoleLogger)
    * [new ConsoleLogger()](#new_ConsoleLogger_new)
    * [.timestamp()](#ConsoleLogger+timestamp) ⇒ <code>String</code>
    * [.info(message)](#ConsoleLogger+info)
    * [.debug(message)](#ConsoleLogger+debug)
    * [.warn(message)](#ConsoleLogger+warn)
    * [.error(message)](#ConsoleLogger+error)

<a name="new_ConsoleLogger_new"></a>
### new ConsoleLogger()
Logger object that sends output to the stdout (console.log) and uses
the colors package to highlight info, debug, warn, and error lines.

<a name="ConsoleLogger+timestamp"></a>
### consoleLogger.timestamp() ⇒ <code>String</code>
Return a formatted timestamp string for the logs

**Kind**: instance method of <code>[ConsoleLogger](#ConsoleLogger)</code>  
**Returns**: <code>String</code> - A formatted timestamp string as [YYYY-MM-DD HH:mm:ss.SS]  
<a name="ConsoleLogger+info"></a>
### consoleLogger.info(message)
Logs an info message

**Kind**: instance method of <code>[ConsoleLogger](#ConsoleLogger)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The message |

<a name="ConsoleLogger+debug"></a>
### consoleLogger.debug(message)
Logs a debug message

**Kind**: instance method of <code>[ConsoleLogger](#ConsoleLogger)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The message |

<a name="ConsoleLogger+warn"></a>
### consoleLogger.warn(message)
Logs a warn message

**Kind**: instance method of <code>[ConsoleLogger](#ConsoleLogger)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The message |

<a name="ConsoleLogger+error"></a>
### consoleLogger.error(message)
Logs an error message

**Kind**: instance method of <code>[ConsoleLogger](#ConsoleLogger)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The message |

<a name="ExecutionContext"></a>
## ExecutionContext
**Kind**: global class  

* [ExecutionContext](#ExecutionContext)
    * [new ExecutionContext()](#new_ExecutionContext_new)
    * [._responses](#ExecutionContext+_responses)
    * [.registerActiveGroup(group)](#ExecutionContext+registerActiveGroup)
    * [.unregisterActiveGroup(group)](#ExecutionContext+unregisterActiveGroup)
    * [.getActiveGroup(groupId)](#ExecutionContext+getActiveGroup) ⇒ <code>Object</code>
    * [.getActiveGroups()](#ExecutionContext+getActiveGroups) ⇒ <code>Array.&lt;RequestGroup&gt;</code>
    * [.registerActiveRequest(requestConfig)](#ExecutionContext+registerActiveRequest)
    * [.unregisterActiveRequests(requestConfig)](#ExecutionContext+unregisterActiveRequests)
    * [.getActiveRequest(requestName)](#ExecutionContext+getActiveRequest) ⇒ <code>[Request](#Request)</code>
    * [.getActiveRequests()](#ExecutionContext+getActiveRequests) ⇒ <code>[Array.&lt;Request&gt;](#Request)</code>
    * [.requestData(groupId, requestName)](#ExecutionContext+requestData) ⇒ <code>Object</code>
    * [.setRequestData(groupId, requestName, requestData)](#ExecutionContext+setRequestData)
    * [.responseData(groupId, requestName)](#ExecutionContext+responseData)
    * [.setResponseData(groupId, requestName, responseData)](#ExecutionContext+setResponseData)
    * [.getData()](#ExecutionContext+getData) ⇒ <code>Object</code>

<a name="new_ExecutionContext_new"></a>
### new ExecutionContext()
The ExecutionContext object saves the state of the symphony execution, this includes all 
of the active request groups and requests as well as all request and response data.
Requests and responses are organized by group id and request name and are 
accessible through the responseData and requestData.

The ExecutionContext object uses the rwlock module to synchronize access to the internal
data structures.

<a name="ExecutionContext+_responses"></a>
### executionContext._responses
**Kind**: instance property of <code>[ExecutionContext](#ExecutionContext)</code>  
<a name="ExecutionContext+registerActiveGroup"></a>
### executionContext.registerActiveGroup(group)
Registers a request group as currently being executed with the execution context

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  

| Param | Type | Description |
| --- | --- | --- |
| group | <code>Object</code> | The request group object to be registered |

<a name="ExecutionContext+unregisterActiveGroup"></a>
### executionContext.unregisterActiveGroup(group)
Removes a request group from the list fo groups currently being executed

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  

| Param | Type | Description |
| --- | --- | --- |
| group | <code>Object</code> | The request group to be removed from the list |

<a name="ExecutionContext+getActiveGroup"></a>
### executionContext.getActiveGroup(groupId) ⇒ <code>Object</code>
Looks up an returns a request group from the list of currently active groups.

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  
**Returns**: <code>Object</code> - The group object from the active ones, null if it cannot be found  

| Param | Type | Description |
| --- | --- | --- |
| groupId | <code>String</code> | The id of the group to look up |

<a name="ExecutionContext+getActiveGroups"></a>
### executionContext.getActiveGroups() ⇒ <code>Array.&lt;RequestGroup&gt;</code>
Performs a deep copy of the request group list and returns it.

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  
**Returns**: <code>Array.&lt;RequestGroup&gt;</code> - The full list of currently active request groups.  
<a name="ExecutionContext+registerActiveRequest"></a>
### executionContext.registerActiveRequest(requestConfig)
Registers a request as currently being executed

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  

| Param | Type | Description |
| --- | --- | --- |
| requestConfig | <code>[Request](#Request)</code> | A valid request object |

<a name="ExecutionContext+unregisterActiveRequests"></a>
### executionContext.unregisterActiveRequests(requestConfig)
removed a request from the list of active requests

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  

| Param | Type | Description |
| --- | --- | --- |
| requestConfig | <code>[Request](#Request)</code> | A request configuration |

<a name="ExecutionContext+getActiveRequest"></a>
### executionContext.getActiveRequest(requestName) ⇒ <code>[Request](#Request)</code>
Retrieves a request from the list of active requests

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  
**Returns**: <code>[Request](#Request)</code> - The request config  

| Param | Type | Description |
| --- | --- | --- |
| requestName | <code>String</code> | The name of the request |

<a name="ExecutionContext+getActiveRequests"></a>
### executionContext.getActiveRequests() ⇒ <code>[Array.&lt;Request&gt;](#Request)</code>
Performs a deep copy of the list of active requests and return it

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  
**Returns**: <code>[Array.&lt;Request&gt;](#Request)</code> - The list of active requests  
<a name="ExecutionContext+requestData"></a>
### executionContext.requestData(groupId, requestName) ⇒ <code>Object</code>
Reads the request data generated for a specific request during the execution 
of the rcoil.

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  
**Returns**: <code>Object</code> - the request data sent to the remote server  

| Param | Type | Description |
| --- | --- | --- |
| groupId | <code>String</code> | The request group id |
| requestName | <code>String</code> | The name of the request |

**Example**  
```js
var data = context.requestData("group1", "request1");
console.log(JSON.stringify(data, null, 2));
{
  config: requestConfig,
  headers: requestObject.headers,
  url: requestObject.url,
  method: requestObject.method,
  statusCode: requestObject.statusCode,
  body: requestBodyString,
  startTime: Date.now()
}
```
<a name="ExecutionContext+setRequestData"></a>
### executionContext.setRequestData(groupId, requestName, requestData)
Saves a request data to the context. Request data should match this pattern:

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  

| Param | Type | Description |
| --- | --- | --- |
| groupId | <code>String</code> | A request group id |
| requestName | <code>String</code> | A request name |
| requestData | <code>Object</code> | The request data |

**Example**  
```js
{
  config: requestConfig,
  headers: requestObject.headers,
  url: requestObject.url,
  method: requestObject.method,
  statusCode: requestObject.statusCode,
  body: requestBodyString,
  startTime: Date.now()
}
```
<a name="ExecutionContext+responseData"></a>
### executionContext.responseData(groupId, requestName)
Retrieves the response data for a specific request.

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  

| Param | Type | Description |
| --- | --- | --- |
| groupId | <code>String</code> | The request group id |
| requestName | <code>String</code> | The request name |

**Example**  
```js
var data = context.responseData("group1", "request1");
console.log(JSON.stringify(data, null, 2));
{
  headers: resp.headers,
  httpVersion: resp.httpVersion,
  method: resp.method,
  statusCode: resp.statusCode,
  statusMessage: resp.statusMessage,
  body: responseOutputString,
  endTime: Date.now()
}
```
<a name="ExecutionContext+setResponseData"></a>
### executionContext.setResponseData(groupId, requestName, responseData)
Saves a response data in the context. Response data should match this pattern:

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  

| Param | Type | Description |
| --- | --- | --- |
| groupId | <code>String</code> | The request group id |
| requestName | <code>String</code> | The request name |
| responseData | <code>Object</code> | The response data object |

**Example**  
```js
{
  headers: resp.headers,
  httpVersion: resp.httpVersion,
  method: resp.method,
  statusCode: resp.statusCode,
  statusMessage: resp.statusMessage,
  body: responseOutputString,
  endTime: Date.now()
}
```
<a name="ExecutionContext+getData"></a>
### executionContext.getData() ⇒ <code>Object</code>
Retrieves the full request and response data structure for all requests and groups
in a coil.

**Kind**: instance method of <code>[ExecutionContext](#ExecutionContext)</code>  
**Returns**: <code>Object</code> - The full list of requests and responses  
**Example**  
```js
{
  req: { // all requests
    group1: { // grouped by request group
      request1 : {
        config: requestConfig,
        headers: requestObject.headers,
        url: requestObject.url,
        method: requestObject.method,
        statusCode: requestObject.statusCode,
        body: requestBodyString,
        startTime: Date.now()
      },
      ...
    },
    ...
  },
  res: { // all responses
    group1: { // grouped by request group
      request1: {
        headers: resp.headers,
        httpVersion: resp.httpVersion,
        method: resp.method,
        statusCode: resp.statusCode,
        statusMessage: resp.statusMessage,
        body: responseOutputString,
        endTime: Date.now()
      },
      ...
    },
    ...
  }
}
```
<a name="ExecutionDirector"></a>
## ExecutionDirector
**Kind**: global class  
**Emits**: <code>ExecutionDirector#event:end</code>, <code>[groupStart](#ExecutionDirector+event_groupStart)</code>, <code>[groupEnd](#ExecutionDirector+event_groupEnd)</code>, <code>[requestStart](#ExecutionDirector+event_requestStart)</code>, <code>[requestEnd](#ExecutionDirector+event_requestEnd)</code>  

* [ExecutionDirector](#ExecutionDirector)
    * [new ExecutionDirector(rcoil, options)](#new_ExecutionDirector_new)
    * [.rcoil](#ExecutionDirector+rcoil)
    * [.executionContext](#ExecutionDirector+executionContext)
    * [.options](#ExecutionDirector+options)
    * [.start()](#ExecutionDirector+start) ⇒ <code>[ExecutionContext](#ExecutionContext)</code>
    * [.abort()](#ExecutionDirector+abort)
    * ["abort"](#ExecutionDirector+event_abort)
    * ["groupStart"](#ExecutionDirector+event_groupStart)
    * ["groupEnd"](#ExecutionDirector+event_groupEnd)
    * ["requestStart"](#ExecutionDirector+event_requestStart)
    * ["requestEnd"](#ExecutionDirector+event_requestEnd)

<a name="new_ExecutionDirector_new"></a>
### new ExecutionDirector(rcoil, options)
The ExecutionDirector receives and executes an Rcoil tree. 

Options available are:


| Param | Type | Description |
| --- | --- | --- |
| rcoil | <code>[Rcoil](#Rcoil)</code> | An initialized Rcoil object |
| options | <code>Object</code> | Configuration options for the director |

**Example**  
```js
{
  debug: false,
  logger: new ConsoleLogger();
}
```
<a name="ExecutionDirector+rcoil"></a>
### executionDirector.rcoil
The Rcoil object

**Kind**: instance property of <code>[ExecutionDirector](#ExecutionDirector)</code>  
**Properties**

| Type |
| --- |
| <code>[Rcoil](#Rcoil)</code> | 

<a name="ExecutionDirector+executionContext"></a>
### executionDirector.executionContext
The execution context, this is updated during the execution of the Rcoil
and passed to all callbacks and events.

**Kind**: instance property of <code>[ExecutionDirector](#ExecutionDirector)</code>  
**Properties**

| Type |
| --- |
| <code>[ExecutionContext](#ExecutionContext)</code> | 

<a name="ExecutionDirector+options"></a>
### executionDirector.options
Configuration options for the director. These are passed to the RequestGroup 
and Request players.

**Kind**: instance property of <code>[ExecutionDirector](#ExecutionDirector)</code>  
**Properties**

| Type |
| --- |
| <code>Object</code> | 

<a name="ExecutionDirector+start"></a>
### executionDirector.start() ⇒ <code>[ExecutionContext](#ExecutionContext)</code>
Begins the execution of the Rcoil object

**Kind**: instance method of <code>[ExecutionDirector](#ExecutionDirector)</code>  
**Returns**: <code>[ExecutionContext](#ExecutionContext)</code> - The execution context object that the director will keep updating
  throughout the execution  
<a name="ExecutionDirector+abort"></a>
### executionDirector.abort()
Aborts the execution of an Rcoil.

**Kind**: instance method of <code>[ExecutionDirector](#ExecutionDirector)</code>  
<a name="ExecutionDirector+event_abort"></a>
### "abort"
The abort event is fired whenever the abort method is called on a director and 
all running requests are completed.

**Kind**: event emitted by <code>[ExecutionDirector](#ExecutionDirector)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| context | <code>[ExecutionContext](#ExecutionContext)</code> | The completed execution context |

<a name="ExecutionDirector+event_groupStart"></a>
### "groupStart"
The groupStart event is fired every time the director starts the execution of a 
new request group

**Kind**: event emitted by <code>[ExecutionDirector](#ExecutionDirector)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| group | <code>Object</code> | The request group being started |
| context | <code>[ExecutionContext](#ExecutionContext)</code> | The updated execution context |

<a name="ExecutionDirector+event_groupEnd"></a>
### "groupEnd"
The groupEnd event is fired every time the director completes the execution of a 
request group

**Kind**: event emitted by <code>[ExecutionDirector](#ExecutionDirector)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| group | <code>Object</code> | The request group being started |
| context | <code>[ExecutionContext](#ExecutionContext)</code> | The updated execution context |

<a name="ExecutionDirector+event_requestStart"></a>
### "requestStart"
The requestStart event is fired every time the director starts the execution of a 
request

**Kind**: event emitted by <code>[ExecutionDirector](#ExecutionDirector)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| groupId | <code>String</code> | The request group id the request belongs to |
| request | <code>[Request](#Request)</code> | The request being started |
| context | <code>[ExecutionContext](#ExecutionContext)</code> | The updated execution context |

<a name="ExecutionDirector+event_requestEnd"></a>
### "requestEnd"
The requestEnd event is fired every time the director completes the execution of a 
request

**Kind**: event emitted by <code>[ExecutionDirector](#ExecutionDirector)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| groupId | <code>String</code> | The request group id the request belongs to |
| request | <code>[Request](#Request)</code> | The completed request |
| context | <code>[ExecutionContext](#ExecutionContext)</code> | The updated execution context |

<a name="RequestPlayer"></a>
## RequestPlayer
**Kind**: global class  
**Emits**: <code>[start](#RequestPlayer+event_start)</code>, <code>[end](#RequestPlayer+event_end)</code>, <code>[abort](#RequestPlayer+event_abort)</code>  

* [RequestPlayer](#RequestPlayer)
    * [new RequestPlayer(request, context, options)](#new_RequestPlayer_new)
    * [.start()](#RequestPlayer+start)
    * [.abort()](#RequestPlayer+abort)
    * ["start"](#RequestPlayer+event_start)
    * ["end"](#RequestPlayer+event_end)
    * ["abort"](#RequestPlayer+event_abort)

<a name="new_RequestPlayer_new"></a>
### new RequestPlayer(request, context, options)
RequestPlayer executes requests configured in a request group. The RequestPlayer 
can execute both HTTP and Lambda requests. This object is used internally by the 
RequestGroupPlayer and there should be no need to interact with it from the outside.

RequestPlayer is an EventEmitter.


| Param | Type | Description |
| --- | --- | --- |
| request | <code>Object</code> | A configured Request object |
| context | <code>Object</code> | An initialized ExecutionContext object to keep state across multiple executions |
| options | <code>Object</code> | The options passed to the director |

<a name="RequestPlayer+start"></a>
### requestPlayer.start()
Starts the execution of the Request

**Kind**: instance method of <code>[RequestPlayer](#RequestPlayer)</code>  
<a name="RequestPlayer+abort"></a>
### requestPlayer.abort()
Aborts the execution of the request

**Kind**: instance method of <code>[RequestPlayer](#RequestPlayer)</code>  
<a name="RequestPlayer+event_start"></a>
### "start"
The start event is fired whenever the RequestPlayer begins executing a request

**Kind**: event emitted by <code>[RequestPlayer](#RequestPlayer)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| requestConfig | <code>Object</code> | The original configuration for the request object |
| request | <code>Object</code> | The initialized http.ClientRequest object |
| input | <code>\*</code> | The input generated by the callback function configured in the request object |

<a name="RequestPlayer+event_end"></a>
### "end"
The end event is fired whenever the RequestPlayer completes the execution of a request

**Kind**: event emitted by <code>[RequestPlayer](#RequestPlayer)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| requestConfig | <code>Object</code> | The original configuration for the request object |
| response | <code>Object</code> | The received http.IncomingMessage object |
| output | <code>String</code> | The response body |

<a name="RequestPlayer+event_abort"></a>
### "abort"
The abort event is fired whenever the RequestPlayer aborts an HTTP request

**Kind**: event emitted by <code>[RequestPlayer](#RequestPlayer)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| requestConfig | <code>Object</code> | The original configuration for the request object |

<a name="RequestGroupPlayer"></a>
## RequestGroupPlayer
**Kind**: global class  
**Emits**: <code>[start](#RequestGroupPlayer+event_start)</code>, <code>[end](#RequestGroupPlayer+event_end)</code>, <code>[requestStart](#RequestGroupPlayer+event_requestStart)</code>, <code>[requestEnd](#RequestGroupPlayer+event_requestEnd)</code>  

* [RequestGroupPlayer](#RequestGroupPlayer)
    * [new RequestGroupPlayer(requestGroup, context, options)](#new_RequestGroupPlayer_new)
    * [.start()](#RequestGroupPlayer+start)
    * ["start"](#RequestGroupPlayer+event_start)
    * ["end"](#RequestGroupPlayer+event_end)
    * ["requestStart"](#RequestGroupPlayer+event_requestStart)
    * ["requestEnd"](#RequestGroupPlayer+event_requestEnd)

<a name="new_RequestGroupPlayer_new"></a>
### new RequestGroupPlayer(requestGroup, context, options)
The request group player monitors the execution of a groups of requests and reports
the status through its events. The ExecutionDirector object receives the notifications
from the RequestGroupPlayer and updates the ExecutionContext


| Param | Type | Description |
| --- | --- | --- |
| requestGroup | <code>Object</code> | The request group object to be executed |
| context | <code>[ExecutionContext](#ExecutionContext)</code> | The current execution context |
| options | <code>Object</code> | Configuration options for the player |

<a name="RequestGroupPlayer+start"></a>
### requestGroupPlayer.start()
Starts the execution of a request group object from the Rcoil tree.

**Kind**: instance method of <code>[RequestGroupPlayer](#RequestGroupPlayer)</code>  
<a name="RequestGroupPlayer+event_start"></a>
### "start"
The start event is fired whenever the RequestGroupPlayer begins executing a group

**Kind**: event emitted by <code>[RequestGroupPlayer](#RequestGroupPlayer)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| requestGroup | <code>Object</code> | The request group object that is being executed |

<a name="RequestGroupPlayer+event_end"></a>
### "end"
The end event is fired whenever the RequestGroupPlayer completes the execution of a group

**Kind**: event emitted by <code>[RequestGroupPlayer](#RequestGroupPlayer)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| requestGroup | <code>Object</code> | The completed request group object |

<a name="RequestGroupPlayer+event_requestStart"></a>
### "requestStart"
The requestStart event is fired whenever the RequestGroupPlayer sends the start command
to a RequestPlayer object

**Kind**: event emitted by <code>[RequestGroupPlayer](#RequestGroupPlayer)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| requestGroup | <code>Object</code> | The completed request group object |
| requestConfig | <code>[Request](#Request)</code> | The request configuration passed to the RequestPlayer |
| requestObject | <code>http.ClientRequest</code> | The node.js http/s request object |
| input | <code>\*</code> | The input generated for the request by the callback function |

<a name="RequestGroupPlayer+event_requestEnd"></a>
### "requestEnd"
The requestEnd event is fired whenever the RequestPlayer completes the execution
of a request

**Kind**: event emitted by <code>[RequestGroupPlayer](#RequestGroupPlayer)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| requestGroup | <code>Object</code> | The completed request group object |
| requestConfig | <code>[Request](#Request)</code> | The request configuration passed to the RequestPlayer |
| response | <code>http.IncomingMessage</code> | The response object from the node.js http/s client |
| output | <code>\*</code> | The output returned from the remote server |

<a name="Rcoil"></a>
## Rcoil
**Kind**: global class  

* [Rcoil](#Rcoil)
    * [new Rcoil()](#new_Rcoil_new)
    * [.calls](#Rcoil+calls)
    * [._tmpPositionId](#Rcoil+_tmpPositionId)
    * [._totalRequestGroups](#Rcoil+_totalRequestGroups)
    * [.startGroup(groupId)](#Rcoil+startGroup) ⇒ <code>Object</code>
    * [.afterGroup(groupId)](#Rcoil+afterGroup) ⇒ <code>Object</code>
    * [.addRequest(request)](#Rcoil+addRequest) ⇒ <code>Object</code>
    * [.fromTheBeginning()](#Rcoil+fromTheBeginning) ⇒ <code>Object</code>
    * [.requestGroupsCount()](#Rcoil+requestGroupsCount) ⇒ <code>int</code>
    * [.printCoil()](#Rcoil+printCoil)

<a name="new_Rcoil_new"></a>
### new Rcoil()
The main Rcoil object. This is a tree structure made of request groups and requests.
Multiple requests and request groups can be executed simulatneously.

An Rcoil is meant to be interacted with in a more "human" way using the startGroup,
afterGroup, and addRequest methods.

<a name="Rcoil+calls"></a>
### rcoil.calls
The tree structure containing request groups and requests.

**Kind**: instance property of <code>[Rcoil](#Rcoil)</code>  
**Properties**

| Type |
| --- |
| <code>Array</code> | 

<a name="Rcoil+_tmpPositionId"></a>
### rcoil._tmpPositionId
temporary variable to store the current position in the tree during the 
creation by the start/after/add methods

**Kind**: instance property of <code>[Rcoil](#Rcoil)</code>  
**Properties**

| Type |
| --- |
| <code>String</code> | 

<a name="Rcoil+_totalRequestGroups"></a>
### rcoil._totalRequestGroups
count of the number of request groups in the Rcoil. This is used by the 
director to confirm when the execution is completed

**Kind**: instance property of <code>[Rcoil](#Rcoil)</code>  
**Properties**

| Type |
| --- |
| <code>int</code> | 

<a name="Rcoil+startGroup"></a>
### rcoil.startGroup(groupId) ⇒ <code>Object</code>
Starts a new request group in the tree, the group will be a child of the 
current group (or root of the tree). Request groups created as children are
executed sequentially. 

To create two parallel request groups use the afterGroup method to return to 
the previous node of the tree.

**Kind**: instance method of <code>[Rcoil](#Rcoil)</code>  
**Returns**: <code>Object</code> - The Rcoil object  

| Param | Type | Description |
| --- | --- | --- |
| groupId | <code>String</code> | A unique id for the request group in the tree |

**Example**  
```js
rcoil
  .startGroup("first")
    .startGroup("firstChild")
  .afterGroup("first") // going back to the first request group
    .startGroup("secondChild");
// requests within firstChild and secondChild will be execute simultaneously
```
<a name="Rcoil+afterGroup"></a>
### rcoil.afterGroup(groupId) ⇒ <code>Object</code>
Returns to the given position in the tree.

**Kind**: instance method of <code>[Rcoil](#Rcoil)</code>  
**Returns**: <code>Object</code> - The symphony object  

| Param | Type | Description |
| --- | --- | --- |
| groupId | <code>String</code> | The name of the node we need to walk back to |

<a name="Rcoil+addRequest"></a>
### rcoil.addRequest(request) ⇒ <code>Object</code>
Adds a request to the current request group (started by startGroup or moved to by
afterGroup).

**Kind**: instance method of <code>[Rcoil](#Rcoil)</code>  
**Returns**: <code>Object</code> - The symphony object  

| Param | Type | Description |
| --- | --- | --- |
| request | <code>[Request](#Request)</code> | A configured request object |

**Example**  
```js
rcoil
 .startGroup("testGroup")
   .addRequest(Request.get("listUsers", "https://api.com/listUsers"));
```
<a name="Rcoil+fromTheBeginning"></a>
### rcoil.fromTheBeginning() ⇒ <code>Object</code>
Returns the walker to the root node of the tree

**Kind**: instance method of <code>[Rcoil](#Rcoil)</code>  
**Returns**: <code>Object</code> - The symphony object  
<a name="Rcoil+requestGroupsCount"></a>
### rcoil.requestGroupsCount() ⇒ <code>int</code>
Retrieves the total number of request groups in the this symphony

**Kind**: instance method of <code>[Rcoil](#Rcoil)</code>  
**Returns**: <code>int</code> - The number of request groups  
<a name="Rcoil+printCoil"></a>
### rcoil.printCoil()
Uses console log and unicode tables to print out the structure of the coil

**Kind**: instance method of <code>[Rcoil](#Rcoil)</code>  
<a name="Request"></a>
## Request
**Kind**: global class  

* [Request](#Request)
    * [new Request(name)](#new_Request_new)
    * _instance_
        * [.getUrl()](#Request+getUrl) ⇒ <code>String</code>
        * [.setHttpRequest(httpVerb, config)](#Request+setHttpRequest) ⇒ <code>[Request](#Request)</code>
        * [.setGet(config)](#Request+setGet) ⇒ <code>[Request](#Request)</code>
        * [.setPost(config)](#Request+setPost) ⇒ <code>[Request](#Request)</code>
        * [.setPut(config)](#Request+setPut) ⇒ <code>[Request](#Request)</code>
        * [.setPatch(config)](#Request+setPatch) ⇒ <code>[Request](#Request)</code>
        * [.setDelete(config)](#Request+setDelete) ⇒ <code>[Request](#Request)</code>
        * [.setHead(config)](#Request+setHead) ⇒ <code>[Request](#Request)</code>
        * [.setOptions(config)](#Request+setOptions) ⇒ <code>[Request](#Request)</code>
        * [.setLambda(functionArn, qualifier)](#Request+setLambda) ⇒ <code>[Request](#Request)</code>
        * [.onInput()](#Request+onInput)
    * _static_
        * [.HttpVerb](#Request.HttpVerb)
        * [.get(name, config)](#Request.get) ⇒ <code>[Request](#Request)</code>
        * [.post(name, config)](#Request.post) ⇒ <code>[Request](#Request)</code>
        * [.put(name, config)](#Request.put) ⇒ <code>[Request](#Request)</code>
        * [.patch(name, config)](#Request.patch) ⇒ <code>[Request](#Request)</code>
        * [.head(name, config)](#Request.head) ⇒ <code>[Request](#Request)</code>
        * [.delete(name, config)](#Request.delete) ⇒ <code>[Request](#Request)</code>
        * [.options(name, config)](#Request.options) ⇒ <code>[Request](#Request)</code>
        * [.lambda(name, config)](#Request.lambda) ⇒ <code>[Request](#Request)</code>

<a name="new_Request_new"></a>
### new Request(name)
The Request object contains the configuration for a single backend requests.
The request object can represent both an HTTP request and a Lambda function invocation.

HTTP requests can be created using the static shortcuts or the instance methods. Request
creation methods can receive either a target url or a full request configuration.


| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | A name to uniquely identify the request object |

**Example**  
```js
// To quickly create a get request
var req = Request.get("name", "http://myapi.com/test");

// to sepcify a full configuration
var req = Request.get("name", {
    host: "myapi.com",
    path: "/test",
    port: "80",
    protocol: "http:",
    method: "GET"
});

// Request body can be set using the onInput callback
req.onInput(function(context, requestObject) {
  return {
    request: "body"
  };
});
```
<a name="Request+getUrl"></a>
### request.getUrl() ⇒ <code>String</code>
constructs the full URL of the request from the settings object. For HTTP requests it returns the full
request url, for LAMBDA requests it returns the full function ARN + qualifier.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>String</code> - The URL for the function  
<a name="Request+setHttpRequest"></a>
### request.setHttpRequest(httpVerb, config) ⇒ <code>[Request](#Request)</code>
Sets up the request object as an HTTP request

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - The updated request object  

| Param | Type | Description |
| --- | --- | --- |
| httpVerb | <code>String</code> | The HTTP verb of the request. |
| config | <code>String</code> &#124; <code>Object</code> | This can be a url for the request or a full request object  configuration |

<a name="Request+setGet"></a>
### request.setGet(config) ⇒ <code>[Request](#Request)</code>
Sets up the request object as an HTTP GET request.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - The updated request object  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>String</code> &#124; <code>Object</code> | This can be a url for the request or a full request object |

<a name="Request+setPost"></a>
### request.setPost(config) ⇒ <code>[Request](#Request)</code>
Sets up the request object as an HTTP POST request.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - The updated request object  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>String</code> &#124; <code>Object</code> | This can be a url for the request or a full request object |

<a name="Request+setPut"></a>
### request.setPut(config) ⇒ <code>[Request](#Request)</code>
Sets up the request object as an HTTP PUT request.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - The updated request object  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>String</code> &#124; <code>Object</code> | This can be a url for the request or a full request object |

<a name="Request+setPatch"></a>
### request.setPatch(config) ⇒ <code>[Request](#Request)</code>
Sets up the request object as an HTTP PATCH request.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - The updated request object  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>String</code> &#124; <code>Object</code> | This can be a url for the request or a full request object |

<a name="Request+setDelete"></a>
### request.setDelete(config) ⇒ <code>[Request](#Request)</code>
Sets up the request object as an HTTP DELETE request.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - The updated request object  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>String</code> &#124; <code>Object</code> | This can be a url for the request or a full request object |

<a name="Request+setHead"></a>
### request.setHead(config) ⇒ <code>[Request](#Request)</code>
Sets up the request object as an HTTP HEAD request.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - The updated request object  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>String</code> &#124; <code>Object</code> | This can be a url for the request or a full request object |

<a name="Request+setOptions"></a>
### request.setOptions(config) ⇒ <code>[Request](#Request)</code>
Sets up the request object as an HTTP OPTIONS request.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - The updated request object  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>String</code> &#124; <code>Object</code> | This can be a url for the request or a full request object |

<a name="Request+setLambda"></a>
### request.setLambda(functionArn, qualifier) ⇒ <code>[Request](#Request)</code>
Sets up the request object as a Lambda function invocation

**Kind**: instance method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - The updated request object  

| Param | Type | Description |
| --- | --- | --- |
| functionArn | <code>String</code> | A valid Lambda function ARN |
| qualifier | <code>String</code> | A Lambda function version or alias |

<a name="Request+onInput"></a>
### request.onInput()
Adds a callback function that will be executed just before the request is executed.
Use the function to return an input for the request. The function will receive the context
as a paramter.

If the Request is an HTTP request then the input function will receive both the context 
and the populated http.ClientRequest object. If it's a Lambda invoke the callback will
only receive the context.

**Kind**: instance method of <code>[Request](#Request)</code>  
**Example**  
```js
Request.post("createUser2", "http://myapi.com/createUser2")
  .onInput(function(context, requestObject) {
     // use the context object to read the response from a previous request
     var tmpResp = context.responseData("test", "createUser1");
     return JSON.parse(tmpResp.body);
  });
```
<a name="Request.HttpVerb"></a>
### Request.HttpVerb
An object to simplify the creation of HTTP requests

**Kind**: static property of <code>[Request](#Request)</code>  
**Roperty**: <code>Object</code>  
**Example**  
```js
var r = new Request("requestName");
r.setHttpRequest(Request.HttpVerb.GET, "http://api.com/test");
```
<a name="Request.get"></a>
### Request.get(name, config) ⇒ <code>[Request](#Request)</code>
Creates a GET HTTP request. Can receive a url for the request or a full configuration object.

**Kind**: static method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - An initialized request object  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | A name that uniquely identifies the request |
| config | <code>String</code> &#124; <code>Object</code> | A url string or a request configuration |

<a name="Request.post"></a>
### Request.post(name, config) ⇒ <code>[Request](#Request)</code>
Creates a POST HTTP request. Can receive a url for the request or a full configuration object.

**Kind**: static method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - An initialized request object  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | A name that uniquely identifies the request |
| config | <code>String</code> &#124; <code>Object</code> | A url string or a request configuration |

<a name="Request.put"></a>
### Request.put(name, config) ⇒ <code>[Request](#Request)</code>
Creates a PUT HTTP request. Can receive a url for the request or a full configuration object.

**Kind**: static method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - An initialized request object  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | A name that uniquely identifies the request |
| config | <code>String</code> &#124; <code>Object</code> | A url string or a request configuration |

<a name="Request.patch"></a>
### Request.patch(name, config) ⇒ <code>[Request](#Request)</code>
Creates a PATCH HTTP request. Can receive a url for the request or a full configuration object.

**Kind**: static method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - An initialized request object  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | A name that uniquely identifies the request |
| config | <code>String</code> &#124; <code>Object</code> | A url string or a request configuration |

<a name="Request.head"></a>
### Request.head(name, config) ⇒ <code>[Request](#Request)</code>
Creates a HEAD HTTP request. Can receive a url for the request or a full configuration object.

**Kind**: static method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - An initialized request object  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | A name that uniquely identifies the request |
| config | <code>String</code> &#124; <code>Object</code> | A url string or a request configuration |

<a name="Request.delete"></a>
### Request.delete(name, config) ⇒ <code>[Request](#Request)</code>
Creates a DELETE HTTP request. Can receive a url for the request or a full configuration object.

**Kind**: static method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - An initialized request object  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | A name that uniquely identifies the request |
| config | <code>String</code> &#124; <code>Object</code> | A url string or a request configuration |

<a name="Request.options"></a>
### Request.options(name, config) ⇒ <code>[Request](#Request)</code>
Creates a OPTIONS HTTP request. Can receive a url for the request or a full configuration object.

**Kind**: static method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - An initialized request object  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | A name that uniquely identifies the request |
| config | <code>String</code> &#124; <code>Object</code> | A url string or a request configuration |

<a name="Request.lambda"></a>
### Request.lambda(name, config) ⇒ <code>[Request](#Request)</code>
Creates a Lambda request give a Lambda function ARN.

**Kind**: static method of <code>[Request](#Request)</code>  
**Returns**: <code>[Request](#Request)</code> - An initialized request object  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | A name that uniquely identifies the request |
| config | <code>String</code> &#124; <code>Object</code> | A valid Lambda function ARN |

<a name="treeWalkerCallback"></a>
## treeWalkerCallback : <code>function</code>
the process function needs to return an object with 2 properties: 
a boolean to tell the walker to return and a value to return.

**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>\*</code> | The key of the current property in the tree |
| value | <code>\*</code> | The value for the property |

**Example**  
```js
function(key, value) {
  return { shouldReturn: false, value: value }
}
```
<a name="inputCallback"></a>
## inputCallback : <code>function</code>
the input function generates and returns request bodies for the coil's requests.
The callback is triggered by the RequestPlayer before it starts each request. When
starting an HTTP request the input callback is triggered with the ExecutionContext
and the generated http.ClientRequest object. When invoking a Lambda function the
callback simply receives the context.

**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| executionContext | <code>[ExecutionContext](#ExecutionContext)</code> | The populated execution context object |
| httpRequest | <code>http.ClientRequest</code> | The generated HTTP request |

**Example**  
```js
// for HTTP requests
function(executionContext, httpRequest) {
  httpRequest.setHeader("x-customHeader", "customHeaderValue");

  return { 
    requestBodyParam1 : "value",
    requestBodyParam2 : "value2"
  }
}

// for Lambda invocations
function(executionContext) {
  return {
    lambdaEventProperty1: "value1",
  }
}
```
