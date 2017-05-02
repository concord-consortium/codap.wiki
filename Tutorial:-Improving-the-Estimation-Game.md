This guide was originally shared by Tim Erickson of EEPS Media for the [Data Science Education Technology 2017 Conference](http://codap.concord.org/dset/).

# Assumptions!

We assume that you have set up your local web server, on your computer, and downloaded the starter files. If you have not, refer to the Getting Started document, [here](https://github.com/concord-consortium/codap/wiki/Developer-Guide).

You should also know how to edit these files, possibly using TextEdit or NotePad or some other text editor.
These instructions assume you are using Chrome on a Mac. Make appropriate adjustments if you are not.

# First, play the game
In your browser,  go to 

`http://localhost/dset `

to see our start page. Under Session 1, for the “Vanilla” Mac setup, click the link to go to the game, which is at a much longer URL that you don’t want to type. 

You will see something like the illustration. 

![](http://imgur.com/Dy9xWgS)

Bookmark the link, just in case.

To play the game, press **New Game**. A black circle will appear in the blue rectangle. Now imagine that the blue rectangle represents the range [0, 1]. Where is the center of the black circle? It will be some decimal between zero and one. Make an estimate of the value, enter it in the text box, and press **Submit** estimate. Do this ten times to finish the game. You’ll get a score. 

As you do this, you can see the data you’re generating. Press the **Tables** button in the toolbar to make a table, and **Graph** to make a graph. Drag column headings from the table to graph axes to make your graph.
It will not take you long to discover things that would improve this game. And that’s what this session is about. You will change the program that governs the game, and learn about making plugins in CODAP and, by extension, what’s involved in making web-based data experiences for students. 

You will mostly work on the file called `estim8.js`, in the estim8 folder. If you decide to change what appears in the game, you can edit `estim8.html`. 

This document is short! Too short to do anything very elaborate! So pick something commensurate with your comfort and experience. Here are some ideas, roughly in order of complexity. After the ideas come instructions. The instructions might refer to places in the code by letter; you will find them in the code surrounded by vertical bars, like this: |Q|.
