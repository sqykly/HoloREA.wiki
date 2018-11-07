_as of 10/29_

# Calling functions through the web server API

Holochain applications are divided into modules ("zomes"), which are defined in the application package index ("DNA").  The Zomes each have a section in the DNA that lists the functions they expose publicly.  The web server then responds to POST requests to URLs like this:

_domain and such_/zomeName/functionName

The POST request body must contain _exactly one_ argument to the function.  This is a JSON object whose form is defined by the function itself.  Similarly, the value returned by the server is in the form of a JSON object in the response body.  Since there is no `.json` extension in the URL, the MIME type for the request and response should be set to `"application/json"`.

# Current (poor) organization of the app

_as of 10/29.  All aspects of the module structure are deprecated and will be fixed after GFD._

There are currently three REA zomes in the app:

- Zome `agents` deals with REA Agents and their classifications.  This is the least developed zome and should see limited use.
- Zome `resources` deals with REA Resources and their classifications.  While there are a variety of accessible data on the objects it defines, consumes, and produces, the functional behavior exposed by this zome is currently limited to retrieving lists of events for operations in...
- Zome `events` deals with REA Events and supporting structures.  By far the most developed module.

# Reference

## Common structures

### `Hash<Type>`: `type`

Holochain stores data in a distributed hash table (DHT).  Entries into the DHT (including all HoloREA data) are not available by any path, URL, or query; they can only be referred to by their hash, which is a spurious-looking string of letters and numbers.  These can only be obtained as the fields or elements of objects returned by module functions.  While there is no way to differentiate between hashes that refer to different types, they are always documented as being the hash _of a particular type_.  When a function gives you a `Hash<T>` in its result, that hash is _only_ valid as an argument documented as `Hash<T>`, not any other `Hash`.

### `QuantityValue`: `struct`

A POD struct that expresses a unit of measure and quantity.  HoloREA uses these _strictly_ by value, never storing them on the DHT and never referring to them by a `Hash`.

*Properties*
- `string` `units`: The unit of measure.  If, for some reason, you need complicated units:
  - `"unit*otherUnit"` is the result of multiplying two quantities with unlike units.  
    - Example: man hours = `"man*hours"`
  - `"unit^exponent"` is the result of multiplying two quantities with the same unit.  
    - Example: square feet = `"feet^2"`
    - Example: kilometers per hour = `"km*hr^-1"`
  - `""` (blank string) is known in some circles as "Each".  Use this to indicate a quantity of something that only comes in units of itself.
    - Example: photons = `""`
  - `"%"` is a percentage.  Maybe we'll use it to indicate an interest rate or a discount or something.
 - `number` `quantity`: How many of `units` is indicated by the `QuantityValue`.

### `Date`: `type`

Alias for `unsigned integer`.  The number of milliseconds since January 1, 1970.  Not useful to humans, but easy to compare and calculate differences on, so this is how it's stored internally.  Convert it to a real date using:

    realDate = new Date(wackyIntegerDate);

### `VfObject`: `class`

Carries the properties that any object in the ValueFlows ontology can have.

**Properties**
- (optional) `string` `name`: A not-necessarily-unique name.
- (optional) `string` `note`: A note.
- (optional) `string<uri>` `url`: A link with more information.
- (optional) `string<uri>` `image`: A link to a picture.

### `CrudResponse<T>`: `class`

A structure that is intended to provide complete information on an object of type `T` when it is created, read, updated, or deleted.

**Properties**
- `object` `error`: if the operation caused an error, the information will be copied here.
  - `string` `error.name`: The name of the error.
  - `string` `error.message`: The error message.
  - `string` `error.stack`: Call stack.
- [`Hash`](#hash-type)`<T>` `hash`: The object's hash on the DHT.
- `T` `entry`: The object itself.
- `string` `type`: The name of the type as listed in the DNA.  This is identical to the class name.

## `agents` module

### `EconomicAgent`: `class extends` [`VfObject`](#vfobject-class)

Exists nominally.  Use the inherited properties or the location to make it unique so their hashes don't collide.

**Properties**
- (optional) [`Location`](#location-type) `primaryLocation`: Where is this agent, usually?

### `createAgent`: `function`

Creates an agent and returns its data, hash, and any errors.

- to call: POST /agents/createAgent/
- argument: [`EconomicAgent`](#economicagent-class-extends-vfobject) The properties of the agent to create.
- returns: [`CrudResponse`](#crudresponset-class)`<EconomicAgent>` Any errors or the data and hash of the agent.

### `getOwnedResources`: `function`

Returns the resources belonging to the specified agents.  _The "ownership" terminology is deprecated and will be replaced by agent resource roles._

- to call: POST /agents/getOwnedResources/
- argument: `object`
  - [`Hash`](#hashtype-type)`<`[`EconomicAgent`](#economicagent-class-extends-vfobject)`>`[] `agents`: the agents whose resources should be catalogued.
  - (optional) [`Hash`](#hashtype-type)`<`[`ResourceClassification`](#resourceclassification-class-extends-vfobject)`>`[] `types`: a list of classifications.  Only resources classified as one of these will be included.
- returns: dictionary [`Hash`](#hashtype-type)`<`[`EconomicAgent`](#economicagent-class-extends-vfobject)`>`: a hash from `agents`.  All valid agents from `agents` should be included.
  - dictionary [`Hash`](#hashtype-type)`<`[`ResourceClassification`](#resourceclassification-class-extends-vfobject)`>`: a resource classification hash.  Child elements under this key belong to this classification.  If the given agent is not the owner of one or more resources of this class, the key will be missing.
    - [`Hash`](#hashtype-type)`<`[`EconomicResource`](#economicresource-class-extends-vfobject)`>`[]

## `resources` module

### `ResourceClassification`: `class extends` [`VfObject`](#vfobject-class)

A categorization of resources.  Mostly nominal.

**Properties**
- `string` `defaultUnits`: a resource instance will have these units by default.
- link [`CrudResponse`](#crudresponset-class)`<`[`EconomicResource`](#economicresource-class-extends-vfobject)`>` `classifies`

### `EconomicResource`: `class extends` [`VfObject`](#vfobject-class)

Represents an observed quantity of some resource.

**Properties**
- [`QuantityValue`](#quantityvalue-struct) `currentQuantity`: as of the last calculation, this is how much of the resource there is.
- [`Hash`](#hash-type)`<`[`ResourceClassification`](#resourceclassification-class-extends-vfobject)`>` `resourceClassifiedAs`: The resource classification that describes this resource (though not implemented in any meaningful way)
- (optional) [`Hash`](#hash-type)`<EconomicResource>` `underlyingResource`: Not implemented in a meaningful way.
  - reciprocal link: `underlies`
- (optional) [`Hash`](#hash-type)`<EconomicResource>` `contains`: Not implemented in a meaningful way.
  - reciprocal link: `inside`
- (optional) `string` `trackingIdentifier`: An identifier for tracking.  Like a serial number or batch number.
- [`Date`](#date-type) `quantityLastCalculated`: The `currentQuantity` is from this moment.  If there are events that affect it more recently, the `currentQuantity` is no longer valid.  Any method returning a resource will check on this, so don't worry about it.
- (temporary) [`Hash`](#hash-type)`<`[`EconomicAgent`](#economicagent-class-extends-vfobject)`>` `owner`: The Agent who owns the resource.  This is for temporary use until ValueFlows explores Agent Resource Roles more precisely.

### `createResourceClassification`: `function`
Creates a resource classification.

- to call: POST /resources/createResourceClassification
- argument: [`ResourceClassification`](#resourceclassification-class-extends-vfobject)
- returns: [`CrudResponse`](#crudresponset-class)`<`[`ResourceClassification`](#resourceclassification-class-extends-vfobject)`>`

### `createEconomicResource`: `function`
Create a resource.

- to call: POST /resources/createEconomicResource/
- argument: [`EconomicResource`](#economicresource-class-extends-vfobject)
- returns: [`CrudResponse`](#crudresponset-class)`<`[`EconomicResource`](#economicresource-class-extends-vfobject)`>`

### `getResourcesInClass`: `function`
Get a list hashes of all resources belonging to a classification.

- to call: POST /resources/getResourcesInClass/
- argument: `object`
  - [`Hash`](#hashtype-type)`<`[`ResourceClassification`](#resourceclassification-class-extends-vfobject)`>` `classification`: The classification whose instances should be returned.
- returns: [`Hash`](#hashtype-type)`<`[`EconomicResource`](#economicresource-class-extends-vfobject)`>`[]

### `getAffectingEvents`: `function`
Get the hashes of all events that have affected a single resource.

- to call: POST /resources/getaffectingevents/
- argument: `object`
  - [`Hash`](#hashtype-type)`<`[`EconomicResource`](#economicresource-class-extends-vfobject)`>` `resource`: The hash of the resource to trace.
 - returns [`Hash`](#hashtype-type)`<`[`EconomicEvent`](#economicevent-class-extends-vfobject)`>`[]

## `events` module

### `TransferClassification`: `class extends` [`VfObject`](#vfobject-class)
**_TODO_**

### `Transfer`: `class extends` [`VfObject`](#vfobject-class)
**_TODO_**

### `Action`: `class extends` [`VfObject`](#vfobject-class)
**_TODO_**

### `EconomicEvent`: `class extends` [`VfObject`](#vfobject-class)
**_TODO_**

### `createTransferClass`: `function`
**_TODO_**

### `createTransfer`: `function`
**_TODO_**


### `createAction`: `function`
**_TODO_**


### `createEvent`: `function`
**_TODO_**


### `traceEvents`: `function`
**_TODO_**


### `trackEvents`: `function`
**_TODO_**


### `traceTransfers`: `function`
**_TODO_**


### `trackTransfers`: `function`
**_TODO_**


### `sortEvents`: `function`
**_TODO_**


### `eventsStartedBefore`: `function`
**_TODO_**


### `eventsStartedAfter`: `function`
**_TODO_**


### `eventsEndedBefore`: `function`
**_TODO_**


### `eventsEndedAfter`: `function`
**_TODO_**

### `eventSubtotals`: `function`
**_TODO_**