# The Data Interactive API
 
**Note about terminology:** This API was originally defined for use in the Data Games project. Thus, the API refers consistently to a 'game' as in 'initGame' and the single global instance of CODAP is known as DG. This may change in the very near future!

The data interactive API has a single entry point for requests from the interactive -- a doCommand() method which takes either a JavaScript object that describes the command to be executed or a JSON-formatted string representation of such a JavaScript object. The general form of this command object is:

## CODAP JavaScript command object

```javascript
{
  action: 'commandName',
  args: { JavaScript object containing command-specific arguments }
}
```

## CODAP JavaScript command result object

```javascript
{
  success: [true/false indicating success/failure]
  ... optional additional properties ...
}
```

## CODAP JavaScript command target

CODAP JavaScript commands can be sent to the CODAP application via the use of a couple of CODAP globals.
This currently relies on the ability of code in the CODAP application and code in the iframe containing
the interactive or simulation being able to access each other's global variables. As a result, this only
works when the CODAP application and the interactive or simulation are (a) hosted on the same site or (b)
appear to be hosted on the same site to the browser via means such as a local **.htaccess** file.
In the future we plan to support a more general communication mechanism such as 
[[https://developer.mozilla.org/en-US/docs/DOM/window.postMessage|window.postMessage]],
which would eliminate the need for any **.htaccess** shenanigans.

The current recommended means of dispatching CODAP commands is simply

```javascript
DG.doCommand(iCmd);
```

This is shorthand for the previous means of dispatch which also still works:

```javascript
DG.currGameController.doCommand(iCmd);
```

## Commands

The command-specific arguments are documented by example in the sections below. Many of the examples are taken from the GuessMyNumber game, which is a simple game used primarily for development purposes.

**initGame**

Provides initial information about the interactive to CODAP. Called when an interactive is first selected by the user.
```javascript
    DG.doCommand( {
      action: 'initGame',
      args: {
        name: "Guess My Number",
        dimensions: { width: 400, height: 250 },
        collections: [
          {
            name: "Rounds",
            attrs: [  { name: "game", type: 'numeric', description: "The game number", precision: 0,
                         defaultMin: 1, defaultMax: 10 },
                      { name: "guesses", type: 'numeric', description: "The number of guesses", precision: 0,
                         defaultMin: 1, defaultMax: 8  }
                  ],
            childAttrName: "round"
          },
          {
            name: "Guesses",
            attrs: [  { name: "trial", type: 'numeric', description: "The trial number", precision: 0,
                         defaultMin: 1, defaultMax: 8 },
                      { name: "guess", type: 'numeric', description: "The number guessed", precision: 0,
                         defaultMin: 0, defaultMax: 100 },
                      { name: "result", type: 'nominal', description: "The result of the trial" }
                    ],
            labels: {
              singleCase: "guess",
              pluralCase: "guesses",
              singleCaseWithArticle: "a guess",
              setOfCases: "trial",
              setOfCasesWithArticle: "a trial"
            },
            // defaults are used to determine the default attributes on graphs, for instance
            defaults: {
              xAttr: "trial",
              yAttr: "guess"
            }
          }
        ],
        // The doCommandFunc is a game/simulation-provided function which can be called by
        // the CODAP application. Currently, it can be used for save/restore of game/simulation state,
        // but other uses are likely to be added as time goes by.
        // See the section on CODAP-to-Game Callbacks for details.
        doCommandFunc: GuessMyNumber.doAppCommand
      }
    });
```
Note that all properties of an attribute are optional except the name.

**Custom attribute colors**

To set the graph legend's colors on a per-attribute or per-category basis, add the 'colormap' parameter to 'initgame' for any attributes that need custom colors.  Uses hex color values or color names [[http://www.w3.org/TR/css3-color/#svg-color]]

```javascript
     { name: "IsAccepted" , type: "nominal" , description: "Is piece an acceptable length?",
        colormap: { 
            "Yes": 'green', 	// kAcceptString
            "No-Short": 'red',	// kRejectShortString
            "No-Long": 'red',	// kRejectLongString
            "Remnant": 'yellow'	// kRemnantString
        }},
    { name: "Log" , type: "numeric" , precision: 0, description: "Log number",
        colormap: { 'attribute-color': '#6f4900'  // brown
        }}				}}
```

**logAction**

Logs the specified action (generally a user action). These log messages are captured by the server and can be retrieved using several log-access utilities.

Arguments:

* **formatStr**: Format string for the log statement. Use %@ for replaceable parameters. The format string follows SproutCore string format conventions, so %@1 can be used for specific identification, etc.
* **replaceArgs**: Array of values used to replace %@ instances in formatStr

```javascript
      DG.doCommand( {
        action: 'logAction',
        args: {
          formatStr: "User set temperature to '%@'",
          replaceArgs: [ theNewTemperature ]
        }
      });
```

The return value is a JavaScript object of the form:
```javascript
{
  success: [true|false indicating success/failure]
}
```

**createComponent**

Creates a new component, e.g. a case table or graph. This can be used to create a default set of components when a particular interactive or simulation is viewed. A similar effect can also be achieved by saving a document that references a particular interactive with a particular set of components in it, but this can be used when the document method is undesirable for some reason.

```javascript
      DG.doCommand( {
        action: 'createComponent',
        args: {
          type: 'DG.TableView',  // or 'DG.GraphView', 'DG.SliderView', 'DG.TextView', 'DG.CalculatorView'
          log: false
        }
      });
```

The return value is a JavaScript object of the form:
```javascript
{
  success: [true|false indicating success/failure]
}
```

**createCollection**

Creates a new collection with the specified attributes.\\
Most interactives don't need to use this command as they can specify their collections in the 'initGame' command. For "games" which determine the properties of their collections at runtime, however, this command allows them to delay the specification of the collection properties. For instance, the "Importer" game uses this technique to create a collection whose properties are derived from the imported data.

```javascript
      DG.doCommand( {
        action: 'createCollection',
        args: {
          name: 'Logs',
          attrs: [{ name: 'cases' }],
          childAttrName: "import",
          log: false
        }
      });
```

The return value is a JavaScript object of the form:
```javascript
{
  success: [true|false indicating success/failure],
  collectionID: [ID of the newly created collection]
}
```

**createCases**

Creates new cases -- generally child cases in a hierarchical data model.\\
The 'createCase' command for creating a single case has been deprecated in favor of this command which has performance as well as convenience advantages. Clients are encouraged to batch up multiple cases where possible, with the proviso that all cases must be children of the same parent case.

```javascript
    DG.doCommand( {
      action: 'createCases',
      args: {
        collection: "Guesses",
        parent: this.openRoundID,
        values: [
                  [ this.trialNum[0], this.guess[0], this.result[0] ],
                  [ this.trialNum[1], this.guess[1], this.result[1] ],
                  [ this.trialNum[2], this.guess[2], this.result[2] ],
                  ...
                ]
      }
    });
```

Note that the data values are currently specified as an array of arrays of values, where the values are assumed to be in the same order as the order in which the attributes were listed in the collection in the call to 'initGame'.

The return value is a JavaScript object of the form:
```javascript
{
  success: [true|false indicating success/failure],
  caseID: [ID of the first newly created case],
  caseIDs: [Array of IDs for the newly created cases
}
```

**openCase**

Creates a new case -- generally a parent case in a hierarchical data model. Requires a subsequent call to 'closeCase' once any child cases have been completed. (Although the data model nominally supports hierarchical data of any depth, the components in the CODAP application currently only support data models with two levels.)
```javascript
      result = DG.doCommand({
                            action: 'openCase',
                            args: {
                              collection: "Rounds",
                              values: [ this.gameNum, this.trialNum ]
                            }
                          });
```
Note that the data values are currently specified in an array, which is assumed to be in the same order as the order in which the attributes were listed in the collection in the call to 'initGame'.

The return value is a JavaScript object of the form:
```javascript
{
  success: [true|false indicating success/failure],
  caseID: [ID of the newly created case]
}
```

Note that the returned caseID may be used in subsequent calls to create child cases.

**updateCase**

Updates the values in an open parent case. This can be used to update the values of the parent case, such as an interactive, during the running of the interactive. For instance, the Score could update as partial progress is achieved.
```javascript
      result = DG.doCommand({
                            action: 'updateCase',
                            args: {
                              collection: "Rounds",
                              caseID: this.openRoundID,
                              values: [ this.gameNum, this.trialNum ]
                            }
                          });
```

The return value is a JavaScript object of the form:
```javascript
{
  success: [true|false indicating success/failure],
}
```

**closeCase**

Completes a parent case previously started with a call to 'openCase'. Can update any values that were not specified with the 'openCase' and/or which may have changed since the call to 'openCase' or the last call to 'updateCase'.

```javascript
      DG.doCommand({
        action: 'closeCase',
        args: {
          collection: "Rounds",
          caseID: this.openRoundID,
          values: [ this.gameNum, this.trialNum ]
        }
      });
```

The return value is a JavaScript object of the form:
```javascript
{
  success: [true|false indicating success/failure],
}
```

**requestFormulaObject**

The interactive issues this command when CODAP should present a formula-edit dialog for entry of a formula.

The code below is from a Flash game written in ActionScript which uses the JSON form of the command object. The arguments to the command are:
* **output:** the name of the attribute for the result of the formula
* **inputs:** array of input variables, i.e. names that can be used in the formula
* **descriptions:** capsule descriptions of each of the input variables

```javascript
var arg:String =
  '{ "action" : "requestFormulaObject" ,' 
  + ' "args" : {' 
  + ' "output" : "desirability" ,' 
  + ' "inputs" : [ "price" , "priceChange" ] ,' 
  + ' "descriptions" : [ "current price of the commodity" , "change in price over the last day" ] ' 
  + '} } ' ;
```

**requestFormulaValue**

Calculates the value of the formula given the specified values of the input variables.
```javascript
  arg =
    '{ "action" : "requestFormulaValue" ,' +
    ' "args" : {' +
    ' "output" : 				"desirability" ,' +
    ' "price" : '	+	this.theCommodities[ cs ].getPrice( )	+ ',' +
    ' "priceChange" : '	+	this.theCommodities[ cs ].getPriceChange( )	+
    '} } ' ;
```

The return value is a JavaScript object of the form:
```javascript
{
  outputName: [the computed value of the formula;
               note that the name of the property is the value of the "output" passed in],
  formula: [a string representation of the formula]
}
```

**requestAttributeValues**

Returns the values of the specified attributes for the specified case.

```javascript
      CODAP.doCommand({
        action: 'requestAttributeValues',
        args: {
          collection: "Games",
          caseID: this.openGameID,
          attributeNames: [ this.gameNum, this.score ]
        }
      });
```

The return value is a JavaScript object of the form:
```javascript
{
  success: [true|false indicating success/failure],
  values: [array of values corresponding to attributeNames argument, in same order]
}
```

**reset**

Resets the data context. This is used when the Data Interactive needs to invalidate the existing collections and the component displays based on the collections. For example, if a Data Interactive is interactively filtering a larger data set for display in CODAP, then the new filter configuration may 
invalidate certain attributes, or cases. The reset command causes the collections to be dropped on the assumption that they will be reintroduced in a possibly changed form.

```javascript
      CODAP.doCommand({
        action: 'reset',
        args: {
        }
      });
```

The return value is a JavaScript object of the form:
```javascript
{
  success: [true|false indicating success/failure]
}
```

**CODAP-to-Interactive (or CODAP-to-simulation) Callbacks**

The main CODAP Interactive API supports callbacks from the interactive or simulation to the CODAP application.
For some purposes, notably save/restore of interactive/simulation state, it is necessary for the
CODAP application to be able to call into the interactive/simulation code. If the interactive/simulation
passes a function for the **'doCommandFunc'** property as part of its **'initGame'** call,
then the CODAP application will call the specified function when the user saves or restores
a document to give the interactive/simulation a chance to save or restore its own state.

The form of the callback function looks like this:

```javascript
CartGame.prototype.doAppCommand = function( iCommand) {
  switch( iCommand.operation) {
  
  // Returns an object of the form { success: {Boolean}, state: {Object} }
  case 'saveState':
    return cartGame.model.saveState();
  
  // iCommand.args.state should be the object that was stored by 'saveState' previously
  // Returns { success: {Boolean} } indicating whether the restore succeeded or not.
  case 'restoreState':
    return cartGame.model.restoreState( iCommand.args && iCommand.args.state);
  
  default:
  }

  return { success: false };
};
```