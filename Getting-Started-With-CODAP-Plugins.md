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

Download our starter files from here, putting the entire folder (called dset) into this “server folder,” i.e., the root directory of your server.

In your browser (we used Chrome) point to http://localhost/dset/
Your server should show the index.html file in that folder. If it does not, perhaps your server is not running. Open the Terminal application and type sudo apachectl start. Reload the page.
(If you are using some other server package such as MAMP, or have directed Apache to serve from some other folder, make appropriate adjustments.)
If you see the page we have created, great! It’s working! You will see a link to your “estimate” game. Click it to play. It should open up inside CODAP, so you can create a table to display your moves and a graph to graph them. As you make new moves, the new cases should appear.
