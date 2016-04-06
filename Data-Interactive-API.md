# The Data Interactive API

## Introduction

This document is intended to aid developers of CODAP Data Interactives.
It describes the API by which Data Interactives interact with their CODAP
host environment and send data for presentation by other CODAP components.

### About Data Interactives

Data Interactives are a class of components that may be employed
in a CODAP workspace.
Their role is to provide to CODAP data for analysis.
For example, [Data Games](http://app.codap.concord.org/interactives/)
are Data Interactives that export to CODAP the internal data generated
during the execution of simple video games.
By analyzing this data students can learn how
to improve his or her performance in the game.
The [Inquiry Space project](http://concord.org/projects/inquiryspace)
created
[a number of Data Interactives](http://lab.concord.org/interactives.html)
for sensor- or simulation-based investigation of the physical world.
A student can perform an experiment and then export the data he or she
created to CODAP for immediate analysis.

Data Interactives are loosely coupled with CODAP. They can be considered to be
plug-ins in this respect.
They need not have the same origin web server as the CODAP instance in which
they are run.
They are contained in IFrames and communicate with the CODAP engine through
PostMessage-based transport.

## About IFramePhone

The Data Interactives API uses
[IFramePhone](https://github.com/concord-consortium/iframe-phone) as a transport
library to implement communication between an installed Data Interactive and
CODAP.
IFramePhone is a wrapper for the PostMessage API. It simplifies the
establishment of the connection and implements a simple remote procedure call
 (RPC) interface.

CODAP defines command object structures and response object structures
that are passed through the IFramePhone connectors to the CODAP instance.
In most cases, the Data Interactive initiates a command and passes a callback
to receive the response object.
Some commands are initiated from the CODAP side. The mechanics of IFramePhone
interchange are the same in either case.

### Definitions

  * **Case:** An individual record or relation.
  Cases have attributes.
  * **Attribute:** A field of a Case record.
  Cases of a given Collection all have the same set of Attributes.
  * **Collection:** A set of Cases with the same set of Attributes. Typically,
  Data Interactives will define a parent and a child Collection where zero, one,
  or many child Cases are associated with each parent case and exactly one
  parent case associate with each child case.

## API Overview

### About Data Interactive-CODAP Communication Patterns

CODAP is oriented to the handling of hierarchically structured data.
Often, the hierarchy is a natural consequence of the repetition of a
process in the Data Interactive. For example, in scientific data
interactives, the hierarchy will come about from the repetition of an
experiment.
The parent collections will describe the overall conditions and
parameters of experiments, and the child collections,
the samples taken during the execution of each experiment.
Similarly, Data Games hierarchies are built on the natural repetitions built
into game play.
A Game Data Interactive will have parent collections that represent the
conditions and outcomes of the games,
and the child collections will describe the moves or other events that occurred
during the play of an individual game.
The execution of such a program will be like this:

  * Set up environment
  * In a loop repeat:
    * Begin an experiment (or game)
    * Collect experimental samples (or game moves)
    * Conclude experiment (or game)

A Data Interactive following the above pattern would look like this:

  * *Set up environment*
    * Initialize IFramePhone connection
    * Initialize the Data Interactive in CODAP by calling *initGame*
  * *In a loop repeat*:
    * *Begin an experiment (or game)*
      * Call *openCase* to create the parent case.
        In the callback, fetch and store the case id.
    * *Collect experimental samples (or game moves)*
      * Call *createCase* to create a child case for each sample or game move.
    * *Conclude experiment (or game)*
      * Call *closeCase* to close the parent case.


### Required Dependencies

This API requires the
[IFramePhone Library](https://github.com/concord-consortium/iframe-phone.git).
It may be included in your HTML page, like this:
```html
  <script src="js/iframe-phone.js" language="javascript"></script>
```
There are no other dependencies for a Data Interactive.
The Data Interactive will be placed in an IFrame and will be a draggable,
resizable component within the CODAP workspace.

### Establishing a IFramePhone link to CODAP

As soon as possible during the initialization process of the javascript you
should initiate a communication link with the CODAP application.
This permits exchange of messages between the Data Interactive and CODAP.
Like this:

```javascript
this.codapPhone = new iframePhone.IframePhoneRpcEndpoint(
  doCommandHandler, "data-interactive", window.parent);
```

Arguments:

  * handler: a function to respond to commands initiated from CODAP, see, [CODAP-Initiated Actions](#codap-initiated-actions).
  * name: a string identifying the Data Interactive to CODAP. The value **must** be "data-interactive".
  * target: the parent element. Generally you will pass *window.parent*.

Returns: an IFramePhone instance. This object has a method, *call*,
that is used to issue commands to CODAP.

## Data Interactive-Initiated Commands

The command-specific arguments are documented by example in the sections
below.
Command objects generally look like this:

```javascript
{
  action: 'commandName',
  what: {JavaScript object containing command-specific arguments},
  values: {Optional JavaScript object containing data relevant to the action}
}
```

Response objects look like this:

```javascript
{
  success: [true/false indicating success/failure]
  ... optional additional properties ...
}
```

### create | update | get | delete

Causes CODAP to create, update, get, or delete one of several kinds of objects.

#### interactiveFrame

Used to pass information relevant to the embedding of the interactive's iFrame in CODAP.
The 'create' action is not supported, because, the frame will have already been created
for the Data Interactive to exist. If the action is 'delete', CODAP will delete the
Data Interactive's component, causing the Data Interactive to be deleted.

#### The interactiveFrame object

```JavaScript
{
  name: /* {String} The name of the interactive frame, will be synthesized by codap from the data interactive url. */
  title: /* {String} Settable and modifiable by the interactive, that will appear in the interactive's titlebar */
  version: /* {String} Settable and modifiable by the interactive, that will appear right-justified in the interactive's titlebar */
  dimensions: { /* Defines the dimensions of the interactive's screen real estate. */
    width: {Number in pixels},
    height: {Number in pixels}
  }
}
```

##### Example: interactiveFrame update

Notes:

Send:
```JavaScript
{
  action: 'update',
  what: {
    resource: 'interactiveFrame'
  },
  values: {
    title: DataCard,
    version: 1.0,
    dimensions: {
      width: 320,
      height: 240
    }
  }
}
```
Receive:
```JavaScript
{
  success: true
}
```
##### Example: interactiveFrame get

Send:
```JavaScript
{
  action: 'get',
  what: {
    resource: 'interactiveFrame'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    title: DataCard,
    version: 1.0,
    dimensions: {
      width: 320,
      height: 240
    }
  }
}
```

##### Example: interactiveFrame delete

Notes:
  * Will cause the Data Interactive's component to be removed from CODAP, so the data interactive will cease to be. Use with care.

Send:
```JavaScript
{
  action: 'delete',
  what: {
    resource: 'interactiveFrame'
  }
}
```

Receive:
```JavaScript
{
  success: true,
}
```

#### dataContext

Specifies the properties of the set of collections in a hierarchy. An interactive may create more than one data context.
A data context will be created by default for each data interactive, it will be named

##### The dataContext object
```javascript
{
  values: {
    name: /* {String} A unique string by which the interactive will refer to this datacontext. Once set, is cannot be changed.*/
    title: /* {String} Optional string to be used as the title of the case table for this data context. If not provided, _name_ will be displayed.*/
    description: /* {String} Currently not used but may be displayed in the future. */
    collections: /* {Object} Optional specification of collections. (See below for object definition. ) */
  }
}
```

##### Example: data context create
Effect: Creates a data context with the provided name. Will fail if a data context with that name exists.

Notes:
  * The collections for a data context can be created with this command simply by providing the
  collection object in the values property of the request. See below for the structure of the collection object.

Send:
```JavaScript
{
  action: 'create',
  what: {
    resource: 'doc.dataContext'
  }
  values: {
    name: 'DataCard2',
    title: 'A second data set'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    id: 2,
    name: 'DataCard2',
    title: 'A second data set'
  }
}
```
##### Example: dataContext update
Effect: Updates a data context.

Notes:
  * The data context name, once created, cannot be changed.

Send:
```JavaScript
{
  action: 'update',
  what: {
    resource: 'doc.dataContext[DataCard2]'
  }
  values: {
    title: 'A new title for the data set'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    id: 2,
    name: 'DataCard2',
    title: 'A new title for the data set'
  }
}
```
##### Example: dataContext get
Send:
```JavaScript
{
  action: 'get',
  what: {
    resource: 'doc.dataContext[DataCard2]'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    id: 2,
    name: 'DataCard2',
    title: 'A new title for the data set'
  }
}
```
##### Example: dataContext get list
Send:
```JavaScript
{
  action: 'get',
  what: {
    resource: 'doc.dataContext'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    [
      'DataCard',
      'DataCard2'
    ]
  }
}
```
##### Example: dataContext delete
Effect: The named data context will be removed from CODAP and all its associated data.
Send:
```JavaScript
{
  action: 'delete',
  what: {
    resource: 'doc.dataContext[DataCard]'
  }
}
```
Receive:
```JavaScript
{
  success: true,
}
```

#### collection

A collection is a set of cases with a particular group of attributes.
A collection is a part of a Data Context. It may have a parent collection and/or a child collection. If it has a parent collection, then each of its cases will have exactly one parent case in the parent collection.
If it has a child collection, then each member case will have some number of child cases in the child collection.

##### The collection object
```javascript
{
    name: /* {String} A unique string by which the interactive will refer to this collection. Once set, is cannot be changed.*/,
    title: /* {String} Optional string to be used as the title of this collection as reflected in the case table*/,
    description: /* {String} Currently not used but may be displayed in the future.*/,
    parent: /* {String} Name of parent collection. The parent collection should have been created before it can be referred to.*/
    attributes:/* {[Object]} Optional array of attribute objects. The attribute object is defined below.*/,
    labels: /* {Object} Each of these fields is optional. */
    	singleCase: /* {String} used to refer to a single case. E.g. 'observation'*/,
    	pluralCase: /* {String} used to refer to more than one case. E.g. 'observations'*/,
    	singleCaseWithArticle: /* {String} showing how to prefix with an article. E.g. 'an observation'*/,
    	setOfCases: /* {String} used to refer to a group of cases. E.g. 'experiment'*/,
    	setOfCasesWithArticle: /* {String} showing how to prefix a set of cases with an article. E.g. 'an experiment'*/
}
```

##### Example: collection create

Notes:

  * Collection name must be unique within the data context.
  * All collections are assumed to be created within the same data context.
  * Collection attributes can be specified within this request or later in a separate request.
  * A collection hierarchy is a strict hierarchy, so each collection can have at most one parent and child and every collection for each data context is in the hierarchy.

Send:
```JavaScript
{
  action: 'create',
  what: {
    resource: 'doc.dataContext[DataCard2].collections'
  }
  values: [{
      name: 'People',
      title: 'Data about People',
      labels: {
        singleCase: 'person',
        pluralCase: 'people'
      }
    },
    {
      name: 'Measurements',
      title: 'Measurements',
      parent: 'People'
    }
  ]
}
```
Receive:
```JavaScript
{
  success: true,
  values: [{
      id: 3,
      name: 'People',
      title: 'Data about People',
      labels: {
        singleCase: 'person',
        pluralCase: 'people'
      }
    },
    {
      id: 4,
      name: 'Measurements',
      title: 'Measurements',
      parent: 'People'
    }
  ]
}
```
##### Example: collection update

Notes:
  * The collection name, once created, cannot be changed.

Send:
```JavaScript
{
  action: 'update',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[People]'
  }
  values: {
    title: 'Students'
    labels: {
      singleCase: 'student',
      pluralCase: 'students'
    }
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    id: 3,
    name: 'People'
    title: 'Students'
    labels: {
      singleCase: 'student',
      pluralCase: 'students'
    }
  }
}
```
##### Example: collection get
Send:
```JavaScript
{
  action: 'get',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[People]'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    id: 3,
    name: 'People'
    title: 'Students'
    labels: {
      singleCase: 'student',
      pluralCase: 'students'
    }
  }
}
```
##### Example: collection get list

Send:
```JavaScript
{
  action: 'get',
  what: {
    resource: 'doc.dataContext[DataCard2].collections'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    [
      'People',
      'Measurements'
    ]
  }
}
```
##### Example: collection delete

Send:
```JavaScript
{
  action: 'delete',
  what: {
    resource: 'doc.dataContext[DataCard].collections[People]'
  }
}
```
Receive:
```JavaScript
{
  success: true,
}
```

#### attribute

Adds an attribute to a specified collection. Attributes are typed properties of cases. They may be numeric, categorical, or
have a number of other data types.

##### The attribute object

```javascript
{
  	name: /* {String} Optional. If not specified, the name of an attribute is its name when created.*/
    name: /* {String}. Attribute names must be unique within a collection. If attribute names are to be used in formulas, they should not have spaces in them.*/,
    type: /* {'numeric' | 'categorical' | 'qualitative' | 'dateTime'} If not specified, CODAP will decide dynamically whether to treat the attribute as numeric or categorical based on the presence of non-null, non-numeric values.*/,
    description: /* {String} that will appear in various situations when user hovers over attribute name.*/,
    precision: /* {Number} specifying, for numeric attributes the number of digits to the right of the decimal point that will be displayed in case table.*/,
    formula: /* {String} evaluated for each case*/,
    colormap: /* {Object}. See below.*/
}
```

##### Example: attribute create
Effect: Creates attributes.

Notes:

  * Attribute name must be unique within the _data context_.

Send:
```JavaScript
{
  action: 'create',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[Measurements].attributes'
  }
  values: [ {
      name: 'sampleDate',
      title: 'date of sample',
      type: 'dateTime'
    }, {
      name: 'Age',
      title: 'Age',
      type: 'numeric',
      description: 'Age of person in years',
      precision: 0,
    }, {
      name: 'Height',
      title: 'Height',
      type: 'numeric',
      description: 'Height of person in inches',
      precision: 1,
    }, {
      name: 'Flavor',
      title: 'Favorite ice cream flavor',
      type: 'categorical',
    }
  ]
}
```
Receive:
```JavaScript
{
  success: true,
  values: [ {
        id: 6,
        name: 'sampleDate',
        title: 'date of sample',
        type: 'dateTime'
      }, {
        id: 7,
        name: 'Age',
        title: 'Age',
        type: 'numeric',
        description: 'Age of person in years',
        precision: 0,
      }, {
        id: 8,
        name: 'Height',
        title: 'Height',
        type: 'numeric',
        description: 'Height of person in inches',
        precision: 1,
      }, {
        id: 9,
        name: 'Flavor',
        title: 'Favorite ice cream flavor',
        type: 'categorical',
      }
    ]
}
```
##### Example: attribute update
Effect: Updates a attribute.

Notes:
  * The attribute name, once created, cannot be changed.

Send:
```JavaScript
{
  action: 'update',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[People].attributes[Height]'
  }
  values: {
      precision: 2,
    }
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
      id: 8,
      name: 'Height',
      title: 'Height',
      type: 'numeric',
      description: 'Height of person in inches',
      precision: 2,
    }
  }
}
```
##### Example: attribute get
Send:
```JavaScript
{
  action: 'get',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[People].attributes[Height]'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
      id: 8,
      name: 'Height',
      title: 'Height',
      type: 'numeric',
      description: 'Height of person in inches',
      precision: 2,
    }
  }
}
```
##### Example: attribute get list
Send:
```JavaScript
{
  action: 'get',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[Measurements].attributes'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    [
      'SampleDate',
      'Height',
      'Age',
      'Flavor'
    ]
  }
}
```
##### Example: attribute delete
Effect: The named attribute will be removed from the collection.
Send:
```JavaScript
{
  action: 'delete',
  what: {
    resource: 'doc.dataContext[DataCard].collections[Measurements].attributes[Flavor]'
  }
}
```
Receive:
```JavaScript
{
  success: true,
}
```

#### Cases

A case is an item which can be characterized by some knowable attributes. It may be a thing that can be measured and described, or it may be an event or happening. A case may describe the characteristics of an aggregate or it may be an individual member of a larger aggregate.

##### The Case Object

```javascript
{
  parent: ,/* {String} Case selector */
  values: /* {Object} key/value pairs, one for each attribute that gets a value. Key is attribute name.*/
}
```

##### Example: case create
Effect: Creates cases.

Notes:


Send:
```JavaScript
{
  action: 'create',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[Measurements].cases'
  }
  values:[
    {
      parent: 12,
      values: [
        SampleDate: '12/1/2015',
        Age: 12,
        Height: 66,
        Favorite: 'Vanilla'
      ]
    }, {
      parent: 13,
      values: [
        SampleDate: '12/1/2015',
        Age: 11,
        Height: 63,
        Favorite: 'Rocky Road'
      ]
    }
  ]
}
```
Receive:
```JavaScript
{
  success: true,
  values: [
    {
      id: 15,
      parent: 12,
      values: {
        SampleDate: '12/1/2015',
        Age: 12,
        Height: 66,
        Favorite: 'Vanilla'
      }
    }, {
      id: 16,
      parent: 13,
      values: {
        SampleDate: '12/1/2015',
        Age: 11,
        Height: 63,
        Favorite: 'Rocky Road'
      }
    }
  ]
}
```
##### Example: case update
Effect: Updates a case.

Notes:

Send:
```JavaScript
{
  action: 'update',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[People].cases[15]'
  }
  values: {
    values: {
      Favorite: 'Chocolate',
    }
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
      id: 15,
      parent: 12,
      values: {
        SampleDate: '12/1/2015',
        Age: 12,
        Height: 66,
        Favorite: 'Chocolate'
      }
  }
}
```
##### Example: case get
Send:
```JavaScript
{
  action: 'get',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[People].cases[15]'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
      id: 8,
      name: 'Height',
      title: 'Height',
      type: 'numeric',
      description: 'Height of person in inches',
      precision: 2,
    }
  }
}
```
##### Example: case get list
Send:
```JavaScript
{
  action: 'get',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[Measurements].cases'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    [15, 16 ]
  }
}
```
##### Example: case delete
Effect: The named case will be removed from the collection.
Send:
```JavaScript
{
  action: 'delete',
  what: {
    resource: 'doc.dataContext[DataCard].collections[Measurements].cases[15]'
  }
}
```
Receive:
```JavaScript
{
  success: true,
}
```

#### colormap

Adds a colormap to an attribute to a specified attribute. When used as part of
create attribute action, the attribute is implied. Colors are specified as hex
RGB color values or [color names](http://www.w3.org/TR/css3-color/#svg-color).
In addition to specifying the color, a colormap also specifies the order in
which categories belonging to an attribute will be displayed on a graph axis.
Values encountered without corresponding colormap properties are placed at the end.

##### The colormap object
```javascript
{
    attributeColor: /* {Color. For numeric legends, sets the hue displayed.*/,
    categoryColors: /* {Object} Hash of category names and color values. E.g.
        {Name of first category}: {Color}
        {Name of second category}: {Color}
        ...
        {Name of last category}: {Color}
    */
    blockDisplayOfEmptyCategories: /* {Boolean} Default is true. If false, categories for which there are no values will still show up on categorical axes.*/
}
```

##### Example: colormap create for category attribute
Effect: Creates colormaps.

Notes:

Send:
```JavaScript
{
  action: 'create',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[Measurements].attributes[Flavor].colormap'
  }
  values: {
    categoryColors: {
      Vanilla: 'white',
      'Rocky Road': 'tan',
      Chocolate: 'brown',
    },
    blockDisplayOfEmptyCategories: false
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
      categoryColors: {
        Vanilla: 'white',
        'Rocky Road': 'tan',
        Chocolate: 'brown',
      },
      blockDisplayOfEmptyCategories: false
    }
}
```
##### Example: colormap create for numeric attribute
Effect: Creates colormaps.

Notes:

Send:
```JavaScript
{
  action: 'create',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[Measurements].attributes[Height].colormap'
  }
  values: {
    attributeColor: blue,
    blockDisplayOfEmptyCategories: false
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    attributeColor: blue,
    blockDisplayOfEmptyCategories: false
  }
}
```
##### Example: colormap update
Effect: Updates a colormap.

Notes:

Send:
```JavaScript
{
  action: 'update',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[People]
    .attributes[Height].colormap'
  }
  values: {
    blockDisplayOfEmptyCategories: false
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    attributeColor: blue,
    blockDisplayOfEmptyCategories: true
  }
}
```
##### Example: colormap get
Send:
```JavaScript
{
  action: 'get',
  what: {
    resource: 'doc.dataContext[DataCard2].collections[People].attributes[Height].colormap'
  }
}
```
Receive:
```JavaScript
{
  success: true,
  values: {
    attributeColor: blue,
    blockDisplayOfEmptyCategories: true
  }
}
```
##### Example: colormap delete
Effect: The colormap will be removed from the collection.
Send:
```JavaScript
{
  action: 'delete',
  what: {
    resource: 'doc.dataContext[DataCard].collections[Measurements].attributes[Flavor].colormap'
  }
}
```
Receive:
```JavaScript
{
  success: true,
}
```

#### logAction

Tells CODAP to stream a given string. A logAction can only be created, not updated or gotten.

##### The logAction object
```javascript
{
  formatStr: /* Format string for the log statement. Use %@ for replaceable parameters. The format string follows SproutCore string format conventions, so %@1 can be used for specific identification. E.g. 'Launched rocket with %@ engine toward %@' */,
  replaceArgs: /* [*] An array of values used to replace %@ instances in formatStr. E.g. ['red', 'satellite']*/
}
```

##### Example: create logAction
```javascript
{
  action: 'create',
  what: {
    type: 'logAction'
  }
  values: {
    formatStr: 'Launched rocket with %@ engine toward %@',
    replaceArgs: ['red', 'satellite']
  }
}
```

#### Components

Components are interactive graphical representations of data.
For example, case tables, graphs, maps and sliders are all components.
Indeed, data interactives are components.
Each component type has its own object structure.

##### The graph object

```javascript
{
  type: 'graph',
  name: /*{String}. Must be unique. */,
  title: /*{String} Optional. Displayed in graph titlebar. If omitted, graph name is used. */,
  dimensions: {
    width: /* {Number} in pixels*/,
    height: /* {Number in pixels */
  },
  position: /*{String} Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.*/,
  dataContext: /* {String} Name of a data context */
  xAttribute: /* {String} An attribute name within the data context */,
  yAttribute: /* {String} An attribute name within the data context */,
  y2Attribute: /* {String} An attribute name within the data context */,
  legendAttribute: /* {String} An attribute name within the data context */
}
```

##### The caseTable object
```javascript
{
  type: 'caseTable',
  name: /*{String}. Must be unique. */,
  title: /*{String} Optional. Displayed in graph titlebar. If omitted, graph name is used. */,
  dimensions: {
    width: /* {Number} in pixels*/,
    height: /* {Number in pixels */
  },
  position: /*{String} Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.*/,
  dataContext: /* {String} Name of a data context */
}
```

##### The Map object
```javascript
{
  type: 'map',
  name: /*{String}. Must be unique. */,
  title: /*{String} Optional. Displayed in graph titlebar. If omitted, graph name is used. */,
  dimensions: {
    width: /* {Number} in pixels*/,
    height: /* {Number in pixels */
  },
  position: /*{String} Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.*/,
  dataContext: /* {String} Name of a data context */
  legendAttribute: /* {String} Name of the attribute to be displayed in the legend. Optional. */
}
```

##### The Slider object
```javascript
{
  type: 'caseTable',
  name: /*{String}. Must be unique. */,
  title: /*{String} Optional. Displayed in graph titlebar. If omitted, graph name is used. */,
  dimensions: {
    width: /* {Number} in pixels*/,
    height: /* {Number in pixels */
  },
  position: /*{String} Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.*/,
  dataContext: /* {String} Name of a data context */
}
```

##### The Calculator object
```javascript
{
  type: 'calculator',
  name: /*{String}. Must be unique. */,
  title: /*{String} Optional. Displayed in graph titlebar. If omitted, graph name is used. */,
  dimensions: {
    width: /* {Number} in pixels. Not settable.*/,
    height: /* {Number in pixels. Not settable. */
  },
  position: /*{String} Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.*/,
  dataContext: /* {String} Name of a data context */
}
```

##### The Text object

```javascript
{
  type: 'text',
  name: /*{String}. Must be unique. */,
  title: /*{String} Optional. Displayed in graph titlebar. If omitted, graph name is used. */,
  dimensions: {
    width: /* {Number} in pixels*/,
    height: /* {Number in pixels */
  },
  position: /*{String} Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.*/,
  dataContext: /* {String} Name of a data context */
  value: /*{Number}. Default is 1. This is the value used in formulas that refer to the slider
        by name.*/
}
```

##### The Web object

```javascript
{
  type: 'webView',
  name: /*{String}. Must be unique. */,
  title: /*{String} Optional. Displayed in graph titlebar. If omitted, graph name is used. */,
  dimensions: {
    width: /* {Number} in pixels*/,
    height: /* {Number in pixels */
  },
  position: /*{String} Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.*/,
  dataContext: /* {String} Name of a data context */
}
```
##### Example: create graph component

Send:
```javascript
{
  action: 'create',
  what: {
    resource: 'doc.component'
  }
  values: {
    type: 'graph',
    name: 'HeightAge',
    dimensions: {
      width: 240,
      height: 240
    },
    position: 'top',
	  xAttribute: 'Age',
  	yAttribute: 'Height'
  }
}
```

Receive:
```JavaScript
{
  success: true,
}
```

##### Example: update map component

Tells CODAP to change legend on a map.

Send:
```javascript
{
  action: 'update',
  what: {
    resource: 'doc.component[myMap]'
  }
  values: {
	  legendAttribute: 'Height'
  }
}
```

Receive:
```JavaScript
{
  success: true,
}
```

##### Example: get caseTable component

Tells CODAP to create a case table.

```javascript
{
  action: 'create | update | get | delete',
  what: {
    type: 'caseTable'
  }
  values: {
    name: {Unique string. Optional. If provided, can be used to 'update' and 'get'},
    title: {String. Optional. Displayed in case table titlebar},
    dimensions: {
      width: {Number in pixels},
      height: {Number in pixels}
    },
    position: {String. Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.}
  }
}
```

#### slider

Tells CODAP to create a slider.

```javascript
{
  action: 'create | update | get | delete',
  what: {
    type: 'slider'
  }
  values: {
    name: {Unique string. Optional. If provided, can be used to 'update' and 'get'.
    			Default will be the first available string in the series V1, V2, ...},
    title: {String. Optional. Displayed in slider titlebar},
    dimensions: {
      width: {Number in pixels},
      height: {Number in pixels}
    },
    position: {String. Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.}
    value: {Number. Default is 1. This is the value used in formulas that refer to the slider
    			by name.}
  }
}
```

#### text

Tells CODAP to create a text component.

```javascript
{
  action: 'create | update | get | delete',
  what: {
    type: 'text'
  }
  values: {
    name: {Unique string. Optional. If provided, can be used to 'update' and 'get'.},
    title: {String. Optional. Displayed in text titlebar},
    dimensions: {
      width: {Number in pixels},
      height: {Number in pixels}
    },
    position: {String. Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.}
    value: {Number. Default is the empty string. This is what the user will see in the text component.}
  }
}
```

#### webView

Tells CODAP to create a webView component.

```javascript
{
  action: 'create | update | get | delete',
  what: {
    type: 'webView'
  }
  values: {
    name: {Unique string. Optional. If provided, can be used to 'update' and 'get'.},
    title: {String. Optional. Displayed in webView titlebar},
    dimensions: {
      width: {Number in pixels},
      height: {Number in pixels}
    },
    position: {String. Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.}
    url: {The URL of the web page to be displayed.}
  }
}
```

## Examples

#### Hello World

### Guess My Number Game

Here we show the use of Version 2 API for the Guess My Number game.
