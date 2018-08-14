When announcing a new feature or component, here's a rough outline of what is needed.  This is similar to the [task based guide recipe](https://github.com/IBMStreams/streamsx.documentation/wiki/Task-based-Guides-Recipes) but the focus of these articles is to announce a new feature.  

A general thing to keep in mind when writing is:
* If I were a developer trying to find this article, what keywords would I be using to search for it? 
  * Are those keywords highlighted early in the article?


# Before you Start Writing
> Writing the table of contents was probably the hardest part of the writing process, but it was (now that I look back) the most important part. I knew what I wanted to cover in the book (in a very general sense), but I didn't know exactly how and where each topic would fit. 
>  -- Susan J. Fowler, [How I wrote my first technical book](https://www.susanjfowler.com/blog/2016/10/5/how-i-wrote-my-first-technical-book).

The point is, knowing what you will write and how it should flow is the first step to useful, easy to follow content. 

So please, put together a table of contents **first**. Your article might be short enough to not include it after all, but it is an indispensable way to organize your thoughts and make the writing process seamless.

Examples:
* https://developer.ibm.com/streamsdev/docs/streams-quick-start-guide/
* https://developer.ibm.com/streamsdev/2018/01/12/calculate-moving-averages-real-time-data-streams-designer/
* https://developer.ibm.com/streamsdev/docs/common-patterns-tracking-moving-objects-streams-part-2-geofencing/

The section below outlines things that you should cover, but your outline and table of contents are important to flush out first.

 
## General outline
**Problem statement**: General, user-focused statement(s) describing the problem or need that the new toolkit or component addresses and the benefit they gain from using it.  e.g. 
* Preventing data loss in streaming applications is crucial for many industries.  Streams has introduced a new consistent regions feature to guarantee that all data is processed at least once. In this article, I will discuss this feature, how it works, and how to use it.
* If you are a Streams developer using toolkit A to compute XYZ, you might want to do DEF.  Previously this wasn't possible but now you can with the new ...


## Prerequisites: (optional)
If there is any background information they need to understand this article, mention it here and provide links. What do they need in order to run this tool? How do they get it?

## Overview
Bit more detail in the tool. Organize your article around the following points:
* What does a reader need to know about this feature?
* What are the key takeaways?
* How does it work, without going into too much detail? E.g "This tool provides a set of REST endpoints to allow you to ...".  
* If there are other alternatives, or similar solutions or tooling, mention these and help the user see when they would use this new tool instead of the existing component.  Help them choose.  Mention its features and the problems they solve.  

**Avoid discussing interesting, but unnecessary details about the component.**

## Get started
* Show how to get set up (install/config)
* A couple of simple examples of usage and common configuration options
* Common troubleshooting (what errors might they run into?)

## What next to do

Link to any other content (Articles, Knowledge center) that dive deeper.

