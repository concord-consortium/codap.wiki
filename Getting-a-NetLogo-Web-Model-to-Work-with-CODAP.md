# Overview

[NetLogo](https://ccl.northwestern.edu/netlogo/) models typically produce data. [NetLogo Web](https://github.com/NetLogo/NetLogo/wiki/NetLogo-Web) can export models created with the NetLogo desktop application to standalone, HTML5 web pages. With a bit of modification, these web pages can appear within CODAP as iFrame data interactives that stream their data to CODAP.

This page consists of guidelines for getting this all to happen. Though NetLogo models vary, so there isn't any fixed set of steps that can be followed to do the modification. But there is enough common structure that these guidelines should prove helpful.

# Choosing a Model and Making a Standalone from It

If you're a NetLogo enthusiast, you know that there are thousands of NetLogo models available on the Web, especially at the [NetLogo Models Library](http://ccl.northwestern.edu/netlogo/models/community/index.cgi). Several hundred models come directly with the NetLogo download. Your first step is to choose one that you think will generate data that is interesting to look at with CODAP. (Of course it might be a model that you yourself have created.) Generally, if the model has parameters that control it, it generates time series data, and there is something of interest to measure about the result of a run, the model will generate data will lead to fruitful investigations in CODAP.

Once you have chosen a model, go to 