In this tutorial you will learn how to build a bot with Microsoft Bot Framework from scratch. As programming language node.js is selected. 
This example bot will help users to find the cheapest gas station in a certain radius. Therefore a specially developed API as a node.js package is used. It is also part of this repository and combines the petrol price API Tankerkönig and the geo API OpenCage Geocoding. The creation of the API will not be discussed in this tutorial.

## Prerequisites
- [Node.js](https://nodejs.org) version 8.5 or higher
- [Visual Studio Code](https://visualstudio.microsoft.com/de/)
- API Key from [Tankerkönig](https://creativecommons.tankerkoenig.de/)
- API Key from [OpenCage](https://opencagedata.com/api)

## Step by step instruction
### Create a basic bot
- Create a new folder in which the bot should be placed (e.g. fuel-api)
- Install Yeoman, a tool that can be used to generate a microsoft bot automatically
    ```bash
    npm install -g yo generator-botbuilder
    ```
- Generate an empty bot
    ```bash
   yo botbuilder
    ```
- Copy the folder `fuel-api` from this repository into the root directory of your new empty bot
- Open a terminal within this folder and install node module `node-fetch`
- Create a json file called `apiKeys.json` within `fuel-api` directory and insert your API keys (See example below)
    ```bash
    {
    "geoApi": xxxxxxxxxxxxxxxxxxxxxxx",
    "fuelApi": "xxxxxxxxxxxxxxxxxxxxxxxx"
    }
    ```


