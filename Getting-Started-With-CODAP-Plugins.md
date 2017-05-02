This guide was originally shared by [Tim Erickson](https://bestcase.wordpress.com/about/) of [EEPS Media](http://www.eeps.com/projects/index.html) for the [Data Science Education Technology 2017 Conference](http://codap.concord.org/dset/).

In this guide, you’ll see how a CODAP plugin works. We have made a bare-bones data game; you will alter it.
But to get started, you have to set up a bunch of things on your computer. You are probably in one of three categories:

* You are an experienced programmer, and can almost be left to your own devices.
* You have some experience, or a sense of adventure, and are willing to try setting up your computer yourself.
* You’re a bit more trepid, or pressed for time.

We will begin with quick instructions for an experienced programmer. If they’re enough for you, great! If they’re confusing, we’ll repeat the same steps, actually telling you what to do.

## Experienced Setup

You will be programming a CODAP plugin in JavaScript. 

To make everything work easily, you need to have a working web server on your local computer. Be sure you know how to turn it on, and where it looks for files. On the Mac, by default, this is in `Library/WebServer/Documents/`. 

Download our starter files from [here](https://github.com/concord-consortium/data-science-games/tree/master/gamePrototypes/dset), putting the entire folder (called dset) into this “server folder,” i.e., the root directory of your server.

In your browser (we used Chrome) point to `http://localhost/dset/`

Your server should show the `index.html` file in that folder. If it does not, perhaps your server is not running. Open the Terminal application and type `sudo apachectl` start. Reload the page.

(If you are using some other server package such as MAMP, or have directed Apache to serve from some other folder, make appropriate adjustments.)

If you see the page we have created, great! It’s working! You will see a link to your “estimate” game. Click it to play. It should open up inside CODAP, so you can create a table to display your moves and a graph to graph them. As you make new moves, the new cases should appear.

You will very quickly be dissatisfied with the app, which is the point of this guide: you will choose some bugs to fix or features to implement, depending on your interest and skills. Some ideas appear below, after the detailed instructions.

## Setup for Mortals

You will be programming a CODAP plugin in JavaScript. You’ve never programmed in JavaScript? Don’t worry. We’ll help. Leave a comment or two in our [CODAP Developer Forum](https://codap.concord.org/forums/forum/developer-forum/). It would be good if you have programmed in some language in the last 10 years, but it’s not essential. 

In these instructions, we assume you have a Mac with an updated operating system and that you can use Chrome as your browser. You can still do the tutorial and get a lot out of it if this is not the case, but we strongly recommend that you have accomplished the goals of these setup instructions before you come to the conference. You may need help from some local person (an immortal, perhaps) to do this.

Ready? Here we go. 

To make everything work easily, you need to have a working web server on your local computer. Fortunately, your Mac has one built in. Let’s make sure it’s working. 

In your browser, enter `http://localhost`, and press **return**.

We hope you see the left illustration, not the one on the right:


