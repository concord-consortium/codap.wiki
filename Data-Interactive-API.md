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
  * name: a string identifying the Data Interactive to CODAP. The value **must** be "codap-game".
  * target: the parent element. Generally you will pass *window.parent*.

Returns: an IFramePhone instance. This object has a method, *call*,
that is used to issue commands to CODAP.

## Data Interactive-Initiated Commands

The command-specific arguments are documented by example in the sections
below.
Many of the examples are taken from the
[GuessMyNumber game](https://github.com/concord-consortium/codap-data-interactives/tree/master/GuessMyNumber),
which is a simple game used primarily for development purposes.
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

Used to pass information relevant to the embedding of the interactive's iFrame in CODAP. The 'create' action is not supported, because, the frame will have already been created for the Data Interactive to exist. If the action is 'delete', CODAP will delete the Data Interactive's component, causing the Data Interactive to be deleted.

```JavaScript
{
  action: 'create',
  what: {
    type: 'interactiveFrame'
  },
  values: {
    title: {String that will appear in the interactive's titlebar},
    version: {String that will appear right-justified in the interactive's titlebar},
    dimensions: {
      width: {Number in pixels},
      height: {Number in pixels}
    }
  }
}
```

#### datacontext

Specifies the properties of the set of collections in a hierarchy. An interactive may create more than one datacontext.
```javascript
{
  action: 'create | update | get | delete',
  what: {
    type: 'datacontext'
  },
  values: {
    identifier: {Optional unique string by which the interactive will refer to this
        datacontext},
    title: {String to be used as the title of the case table for this data context}
    description: {String. Currently not used but may be displayed in the future.}
    collections: {Optional specification of collections. (See below)}
  }
}
```

#### collection

Adds a collection to the specified datacontext. When used as part of create datacontext action, the datacontext is implied.

```javascript
{
  action: 'create | update | get | delete',
  what: {
    type: 'collection',
    context: {Optional identifier of the context to which this collection belongs},
    parent: {Optional. Identifier of parent collection}
  },
  values: {
    identifier: {Unique string by which the interactive will refer to this collection},
    title: {String to be used as the title of this collection as reflected in the case table},
    description: {String. Currently not used but may be displayed in the future.},
    attributes:{Optional specification of attributes. See below.},
    labels: { <Each of these fields is optional.>
    	singleCase: {String used to refer to a single case. E.g. 'observation'},
    	pluralCase: {String used to refer to more than one case. E.g. 'observations'},
    	singleCaseWithArticle: String showing how to prefix with an article. E.g. 'an observation'},
    	setOfCases: {String used to refer to a group of cases. E.g. 'experiment'},
    	setOfCasesWithArticle: {String showing how to prefix a set of cases with an article. E.g. 'an experiment'}
  }
}
```
#### attribute

Adds an attribute to a specified collection. When used as part of create collection action, the collection is implied.

```javascript
{
  action: 'create | update | get | delete',
  what: {
    type: 'attribute',
    context: {Optional identifier of the context to which this attribute's collection belongs. Not needed if there is only one context.},
    collection: {Optional identifier of collection to which this attribute belongs. Not needed if there is only one collection.}
  },
  values: {
  	identifier: {Optional. String. If not specified, the identifier of an attribute is its name when created.}
    name: {String. Attribute names must be unique within a collection. If attribute names are to be used in formulas, they should not have spaces in them.},
    type: 'numeric' | 'categorical' | 'qualitative' | 'dateTime' (If not specified, CODAP will decide dynamically whether to treat the attribute as numeric or categorical based on the presence of non-null, non-numeric values.)),
    description: {String that will appear in various situations when user hovers over attribute name.},
    precision: {Number specifying, for numeric attributes the number of digits to the right of the decimal point that will be displayed in case table.},
    formula: {String evaluated for each case},
    colormap: {Object. See below.}
  }
}
```

#### cases

Adds one or more cases to a collection.

```javascript
{
  action: 'create | update | get | delete',
  what: {
    type: 'cases',
    context: {Optional identifier of the context to which this attribute's collection belongs. Not needed if there is only one context.},
    collection: {Optional identifier of collection to which this attribute belongs. Not needed if there is only one collection.}
  },
  values: [
	  	{ parent: {Case selector},
	  	{key/value pairs, one for each attribute that gets a value. Key is attribute name.}
	  	},
	  	...
	  	{ parent: {Case selector},
	  	{key/value pairs, one for each attribute that gets a value. Key is attribute name.}
	  	}
	  ]
}
```

#### colormap

Adds a colormap to an attribute to a specified attribute. When used as part of create attribute action, the attribute is implied. Colors are specified as hex RGB color values or [color names](http://www.w3.org/TR/css3-color/#svg-color). In addition to specifying the color, a colormap also specifies the order in which categories belonging to an attribute will be displayed on a graph axis. Values encountered without corresponding colormap properties are placed at the end.

```javascript
{
  action: 'create | update | get | delete',
  what: {
    type: 'colormap',
    attribute: {Attribute selector}
  },
  values: {
    attributeColor: {Color. For numeric legends, sets the hue displayed.},
    categoryColors: {
        {Name of first category}: {Color}
        {Name of second category}: {Color}
        ...
        {Name of last category}: {Color}
    },
    blockDisplayOfEmptyCategories: {Boolean. Default is true. If false, categories for which there are no values will still show up on categorical axes.}
  }
}
```

#### logAction

Tells CODAP to stream a given string. A logAction can only be created, not updated or gotten.

```javascript
{
  action: 'create',
  what: {
    type: 'logAction'
  }
  values: {
    formatStr: {Format string for the log statement. Use %@ for replaceable parameters. The format string follows SproutCore string format conventions, so %@1 can be used for specific identification. E.g. 'Launched rocket with %@ engine toward %@'},
    replaceArgs: {Array of values used to replace %@ instances in formatStr. E.g. ['red', 'satellite']}
  }
}
```

#### graph

Tells CODAP to create a graph.

```javascript
{
  action: 'create | update | get | delete,
  what: {
    type: 'graph'
  }
  values: {
    identifier: {Unique string. Optional. If provided, can be used to 'update' and 'get'},
    title: {String. Optional. Displayed in graph titlebar},
    dimensions: {
      width: {Number in pixels},
      height: {Number in pixels}
    },
    position: {String. Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.},
	xAttribute: {attribute. See above.},
	yAttribute: {attribute. See above.},
	legendAttribute: {attribute. See above.}
  }
}
```

#### map

Tells CODAP to create a map.

```javascript
{
  action: 'create | update | get | delete,
  what: {
    type: 'map'
  }
  values: {
    identifier: {Unique string. Optional. If provided, can be used to 'update' and 'get'},
    title: {String. Optional. Displayed in graph titlebar},
    dimensions: {
      width: {Number in pixels},
      height: {Number in pixels}
    },
    position: {String. Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.},
	legendAttribute: {attribute. See above.}
  }
}
```

#### caseTable

Tells CODAP to create a case table.

```javascript
{
  action: 'create | update | get | delete,
  what: {
    type: 'caseTable'
  }
  values: {
    identifier: {Unique string. Optional. If provided, can be used to 'update' and 'get'},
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
  action: 'create | update | get | delete,
  what: {
    type: 'slider'
  }
  values: {
    identifier: {Unique string. Optional. If provided, can be used to 'update' and 'get'.
    			Default will be the first available string in the series V1, V2, ...},
    title: {String. Optional. Displayed in slider titlebar},
    dimensions: {
      width: {Number in pixels},
      height: {Number in pixels}
    },
    position: {String. Default is 'top'. If 'bottom' CODAP will position the graph in empty space as close to the bottom of the document as it can manage.}
    value: {Number. Default is 1. This is the value used in formulas that refer to the slider
    			by identifier.}
  }
}
```

#### text

Tells CODAP to create a text component.

```javascript
{
  action: 'create | update | get | delete,
  what: {
    type: 'text'
  }
  values: {
    identifier: {Unique string. Optional. If provided, can be used to 'update' and 'get'.},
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
  action: 'create | update | get | delete,
  what: {
    type: 'webView'
  }
  values: {
    identifier: {Unique string. Optional. If provided, can be used to 'update' and 'get'.},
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
