# Overview

[NetLogo](https://ccl.northwestern.edu/netlogo/) models typically produce data. [NetLogo Web](https://github.com/NetLogo/NetLogo/wiki/NetLogo-Web) can export models created with the NetLogo desktop application to standalone, HTML5 web pages. With a bit of modification, these web pages can appear within CODAP as iFrame data interactives that stream their data to CODAP. Try out the [Wolf-Sheep Predation](http://codap.concord.org/releases/latest/static/dg/en/cert/index.html?moreGames=%5B%7B%22name%22:%22Wolf-Sheep%20Predation%22,%22dimensions%22:%7B%22width%22:550,%22height%22:500%7D,%22url%22:%22http://concord-consortium.github.io/codap-data-interactives//WolfSheep/index.html%22%7D%5D) model as an example.

This page consists of guidelines for getting this all to happen. NetLogo models vary, so there isn't any fixed set of steps that can be followed to do the modification. But there is enough common structure that these guidelines should prove helpful.

# Choosing a Model and Making a Standalone from It

If you're a NetLogo enthusiast, you know that there are thousands of NetLogo models available on the Web, especially at the [NetLogo Models Library](http://ccl.northwestern.edu/netlogo/models/community/index.cgi). Several hundred models come directly with the NetLogo download. Your first step is to choose one that you think will generate data that is interesting to look at with CODAP. (Of course it might be a model that you yourself have created.) Generally, if the model has parameters that control it, it generates time series data, and there is something of interest to measure about the result of a run, the model will generate data that will lead to fruitful investigations in CODAP.

Once you have chosen a model, go to the [NetLogo Web Create Standalone](http://li425-91.members.linode.com:9000/create-standalone) page. There you will choose a library model or a local file from your computer to submit. The result will be a web page that recreates the model without the need for the NetLogo desktop application.

# Preparing to Edit

Make a folder on your local hard drive and from your browser save the full html of the standalone model in it. You need this project folder because there are going to be a couple other files in it as well. You should give the file a name reflecting what you are modeling. For now we'll just assume it's called `MyModel.html`.

Right click (control-click on Mac) each of these two links and choose **Download Linked File**: <a href="https://concord-consortium.github.io/codap-data-interactives/NetLogo%20Web%20Helper%20Files/iframe-phone.js" download=""> iframe-phone.js</a> and <a href="https://concord-consortium.github.io/codap-data-interactives/NetLogo%20Web%20Helper%20Files/nl_codap_helper.js" download=""> nl_codap_helper.js</a>. Move these two files into your project folder along with the `html` file.

You won't have to edit `iframe-phone.js`. It's all set up to provide the low level communication between the iFrame that will hold your model and the surrounding CODAP web application.

# Editing `nl_codap_helper.js`

This file is where you put all the smarts about how and what to communicate to CODAP. There are pretty extensive comments about what to edit.

# Editing `MyModel.html`

This is a big file, about 55,000 lines long! It will bring some text editors to their knees. You don't have a _lot_ of editing to do here, but enough to make it important that the text editor you use is reasonably responsive.

## The Header

You want to reference the two files you downloaded so they get included. The second line of `MyModel.html` will look something like:

    <html><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8"></head>

Add the two line shown here:

    <html><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
          <script type="text/javascript" src="./iframe-phone.js"></script>
          <script type="text/javascript" src="./nl_codap_helper.js"></script>
    </head>

## Three calls

Though the suffix to the file is `.html`, most of the standalone file is actually Javascript. You will be inserting three calls to the routines in the `nl_codap_helper.js` file.

### `codapCallInitGame`
The last of these calls is the easiest. It's at the very bottom of the file and is the call to `codapCallInitGame`. Scroll down and insert the call so the end of the file looks something like this:

    ...
          session.startLoop()
          codapCallInitGame();
        </script>
    </body></html>

After the NetLogo model has initialized everything, we ask it to give CODAP a chance to initialize.

### `codapReset`

The model interface has a Setup button, and in the code there is a corresponding `setup` function. Use your text editor's Find command to find this function, and edit the beginning of it so that it calls `codapReset`. It will probably look something like this:

    ...
      var setup = function() {
          codapReset();
          world.clearAll();
    ...

### `codapGo`

Lastly, the Go button in the interface has a corresponding `go` function in the code. Edit it so that it looks something like this:

    ...
      var go = function() {
        codapGo();
        world.turtles().ask(function() {
    ...

# Trying It Out

## Does It Still Work Standalone?

Launch the edited standalone model in the browser. (Usually this just means double-clicking the file.) It should still work just fine.

## Getting It to Work with CODAP

In a new browser window, launch the [latest release of CODAP](http://codap.concord.org/releases/latest/). Now drag the URL showing in the model window into CODAP's window and drop it there. This should open the model as a component in CODAP.

Press the Tables button on the tool shelf. You should see a case table with the attributes you defined, but no data yet. In the model, press Setup and then Go. Data should start appearing in the table.

## Investigations

The great thing about having a NetLogo model in CODAP is that CODAP keeps all the data from all the runs. This means that you can compare the time series and see how they vary just based on chance, and how they vary based on the settings of the model parameters.