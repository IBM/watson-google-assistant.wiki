# Short Name

Create an agent for rental car reservations

# Short Description

Say "Hey Google" and chat with a reservation agent that you built using conversational AI.

# Offering Type

AI

# Introduction

Built for developers who want to access their chatbots via Google Home, a smart phone, or other devices supported by Google Assistant, this pattern shows how to create a Google Action and a Node.js server to make your Watson Assistant dialogs available when you say "Hey Google...".

# Author

By Mark Sturdevant and Vincent Perrin

# Code

* https://github.com/IBM/watson-google-assistant

# Demo

* N/A

# Video

* TODO

# Overview

This Code Pattern includes a Watson Assistant workspace to demonstrate an implementation of a retail agent that can ask for reservation schedules and specifics. To demonstrate how to test it with Google Assistant devices, we will setup a Google Action that calls out to our Node.js server which interacts with Watson Assistant.

When the reader has completed this Code Pattern, they will understand how to:

* Create a Google Assistant Action that calls out to an HTTPS endpoint
* Launch a Node.js server that can interact with the Google Assistant requests and send responses from Watson Assistant
* Use Watson Assistant to create a retail agent that can have a conversation to gather the information needed to make a reservation

# Flow

![](https://github.com/IBM/watson-google-assistant/raw/master/doc/source/images/architecture.png)

1. User talks or types to Google Assistant.
2. Google Assistant posts text to an HTTPS endpoint.
3. Node.js server calls Watson Assistant to get the response.
4. The response is returned to Google Assistant.
5. Google Assistant replies to the user.

# Included components
* [Google Home](https://support.google.com/googlehome/answer/7029281?hl=en): Powered by the Google Assistant, with [Google Home](https://support.google.com/googlehome/answer/7029281?hl=en) you have command of your music, your home, and your curiosity. Start by saying, for example “Ok Google" or "Hey Google” in English.
* [Watson Assistant](https://www.ibm.com/watson/developercloud/conversation.html): Create a chatbot with a program that conducts a conversation via auditory or textual methods.
* [Redis](https://redis.io/): An open-source, in-memory data structure store, used as a database, cache and message broker.

# Featured technologies
* [Databases](https://en.wikipedia.org/wiki/Database): Repository for storing and managing collections of data.
* [Node.js](https://nodejs.org/): An open-source JavaScript run-time environment for executing server-side JavaScript code.

# Blog

## Blog Title

## Blog Author

## Blog Content

# Links
* [Demo on Youtube](https://www.youtube.com/watch?v=TODO)
* [Create an Alexa skill with Watson Assistant](https://developer.ibm.com/code/patterns/create-an-alexa-skill-with-serverless-and-a-conversation/)
* [Watson Node.js SDK](https://github.com/watson-developer-cloud/node-sdk)

