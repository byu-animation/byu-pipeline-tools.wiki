Welcome to the byu-pipeline-tools wiki!

# Overview

This is a guide to understanding our code base and a basic guide for tool development. If you can understand how these modules work and you can feel comfortable exploring the python module documentation for Maya, Houdini, Mari, and Nuke, then you will be able to easily start making tool.

## How to use the pipeline
The first thing to do is learn about the tools you will be working with. If you are not familiar with the pipeline tools, what they do and how they work then you should read [How to Use the BYU Pipeline Tools](https://byu-animation.github.io/). Next the [Operations section](Operations) gives an overview of how those tools work under the hood.

## Getting Started
If you are new to pipeline tool development head over to the [getting started](Getting-Started) section. It will help you get your feet wet.

## byuam and byugui
The most important things to learn are the [byuam](byuam) and [byugui](byugui) modules. These modules are the heart of the BYU pipeline tools and understanding them and knowing what functions are at your disposal will save you a lot of time.

## All of the files
If you are anything like me then at first all of the files can be a little intimidating. The [project walk-through](Project-Walkthrough) will help you understand what files are where.

## Spaces or Tabs?
We want our code to be consistent. Checkout the [style guide](Style-Guide) to find out how you can help in that endeavor!

## WARNINGS
There is a little bit of name collision that you need to be careful of. HDA could refer to the asset assemblies but it could also refer to it the tools. And there are a couple of things that could be hda directories. Just make sure you are getting the right thing when you are talking about HDAs
