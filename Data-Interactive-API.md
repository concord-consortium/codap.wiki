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

Used to pass information relevant to the embedding of the interactive's iFrame in CODAP. Only 'create' is applicable to interactive.

```JavaScript
{
  action: 'update | get | delete',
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

