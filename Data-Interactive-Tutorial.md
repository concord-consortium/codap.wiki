# Tutorial—A CODAP Data Interactive for Generating Random Numbers

In this tutorial we create an extremely simple data interactive that generates random numbers that appear as samples of numbers in CODAP. Simple as it is, playing with the result can be remarkably informative about sampling. And it's a good starter for more complex simulations.

We'll put everything in a single HTML file, but you may want to break out the Javascript into its own file. The finished file is [here](http://concord-consortium.github.io/codap-data-interactives/RandomNumbers/RandomNumbers.html "RandomNumbers"). If you follow the link, you'll see that the interactive refuses to do anything until you embed it in CODAP.

## The Head

Here are the first 11 lines of HTML:

    <!--This page is an example simulation for CODAP.
        When embedded in CODAP it will generate samples of random numbers.-->
    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="UTF-8">
        <!--These two scripts take care of the communication with CODAP-->
        <script src="http://concord-consortium.github.io/codap-data-interactives/Common/js/iframe-phone.js" language="javascript"></script>
        <script src="http://concord-consortium.github.io/codap-data-interactives/Common/js/codap_helper.js" language="javascript"></script>
        <title>Random Numbers</title>
    </head>

The only things of interest here are the two references to remotely stored Javascript files: `iframe-phone.js` and `codap_helper.js`. To understand their use we need some background about how a data interactive gets embedded in CODAP.

## Embedding iFrames

An iFrame is a web page whose content is encapsulated in a host web page. As long as the iFrame doesn't need to communicate with its host, nothing special needs to be done. But that's not the situation we have here. Our simulation will want to pass numbers to CODAP, its host.

The purpose of `iframe-phone.js` is to open up a communication channel with CODAP using a technology called _postMessage_. We don't have call anything in `iframe-phone` because there is a _helper_.

## The CODAP Helper

CODAP only understands a few things and the embedded data interactive has to know how to say them. The `codap_helper` provides a nice interface for simulations like ours to use. These are `checkForCODAP`, `initSim`, `openCase`, `closeCase`, `createCase`, and `createCases`.

## The Body

    <body bgcolor="white">
    <h1>Random Numbers</h1>
    <form name="form1">
        How many numbers: <input type="text" name="howMany" value="10"><br>
        <input type="button" onClick="RandomNumbers.generateNumbers();" value="Generate Them!">
    </form>
    </body>

