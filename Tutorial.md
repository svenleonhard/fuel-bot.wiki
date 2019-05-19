In this tutorial you will learn how to build a bot with Microsoft Bot Framework from scratch. As programming language node.js is selected. Essentially, the concept of dialogs is taken up. In a dialog sequence some information will be requested step by step and evaluated at the end.
This example bot will help users to find the cheapest gas station in a certain radius. Therefore a specially developed API as a node.js package is used. It is also part of this repository and combines the petrol price API Tankerkönig and the geo API OpenCage Geocoding. The creation of the API will not be discussed.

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
- Delete `bot.js`file

### Create a data class for user information
Create a new file called `userFuelInformation.js` within the root directory of your bot.
A class called `UserFuelInformation` will be used to represent the information collected during the dialog sequence. It contains data about the gasoline type, the selected city and the desired radius.

    class UserFuelInformation {
      constructor(fuelType, city, distance) {
        this.fuelType = fuelType;
        this.city = city;
        this.distance = distance;
      }
    }

    module.exports.UserFuelInformation = UserFuelInformation;
   
### Create management class for dialog bot
- Create a new folder called `bots` in your root direcoty
- Create a new file `dialogBot.js` within this new folder
- The file will contain a `DialogBot` class inherited from `ActivityHandle`. The main task is to forward the activities of the user to the dialog.

### Add fuel dialog class
- Create a new folder called `dialogs` in your root direcoty
- Create a new file `fuelDialog.js` within this new folder
- This class will contain the main code for the dialog sequence
- Some elements have to be imported from the `botbuilder-dialog` module. These include prompts of various types and the construct of the waterfall dialog.
The previously created data class is imported too and stored in a constant. Each prompt gets its own constant.

    ```javascript
      const {
        ChoiceFactory,
        ChoicePrompt,
        ComponentDialog,
        ConfirmPrompt,
        DialogSet,
        DialogTurnStatus,
        NumberPrompt,
        TextPrompt,
        WaterfallDialog
    } = require('botbuilder-dialogs');

    const { UserFuelInformation } = require('../userFuelInformation');
    const CHOICE_PROMPT = 'CHOICE_PROMPT';
    const CONFIRM_PROMPT = 'CONFIRM_PROMPT';
    const NAME_PROMPT = 'NAME_PROMPT';
    const NUMBER_PROMPT = 'NUMBER_PROMPT';
    const USER_FUEL_INFORMATION = 'USER_FUEL_INFORMATION';
    const WATERFALL_DIALOG = 'WATERFALL_DIALOG';
    ```
- Create class `FuelDialog ` extending from `ComponentDialog`. The class has a constructor to add the prompt components to the dialog. In addition, a new waterfall dialog has to be created where the steps of the sequence will be assigned.
    ```javascript
    class FuelDialog extends ComponentDialog {

        constructor(userState, logger) {
            super('fuelDialog');

            this.userFuelInformation = userState.createProperty(USER_FUEL_INFORMATION);

            this.logger = logger;
    
            this.addDialog(new TextPrompt(NAME_PROMPT));
            this.addDialog(new ChoicePrompt(CHOICE_PROMPT));
            this.addDialog(new ConfirmPrompt(CONFIRM_PROMPT));
            this.addDialog(new NumberPrompt(NUMBER_PROMPT, this.distancePromptValidator));
    
            this.addDialog(new WaterfallDialog(WATERFALL_DIALOG, [
                this.fuelTypeStep.bind(this),
                this.cityStep.bind(this),
                this.cityConfirmStep.bind(this),
                this.maximumDistanceStep.bind(this),
                this.summaryStep.bind(this)
            ]));

            this.initialDialogId = WATERFALL_DIALOG;
        }
    }
    ```

### Import fuel API
- Copy the folder `fuel-api` from this repository into the root directory of your new empty bot
- Open a terminal within this folder and install node module `node-fetch`
- Create a json file called `apiKeys.json` within `fuel-api` directory and insert your API keys (See example below)
    ```bash
    {
    "geoApi": xxxxxxxxxxxxxxxxxxxxxxx",
    "fuelApi": "xxxxxxxxxxxxxxxxxxxxxxxx"
    }
    ```


