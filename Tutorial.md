In this tutorial you will learn how to build a bot with Microsoft Bot Framework from scratch. As programming language node.js is selected. Essentially, the concept of dialogs is taken up. In a dialog sequence some information will be requested step by step and evaluated at the end.
This example bot will help users to find the cheapest gas station in a certain radius. Therefore a specially developed API as a node.js package is used. It is also part of this repository and combines the petrol price API Tankerkönig and the geo API OpenCage Geocoding. The creation of the API will not be discussed.

## Prerequisites
- [Node.js](https://nodejs.org) version 8.5 or higher
- [Visual Studio Code](https://visualstudio.microsoft.com/de/)
- [Microsoft Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator/releases/tag/v4.4.1)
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
- Install `botbuilder-dialogs` package within root directory of yor bot
    ```bash
   npm install botbuilder-dialogs
    ```
- Delete `bot.js`file

### Create a data class for user information
Create a new file called `userFuelInformation.js` within the root directory of your bot.
A class called `UserFuelInformation` will be used to represent the information collected during the dialog sequence. It contains data about the gasoline type, the selected city and the desired radius.

    ```javascript
    class UserFuelInformation {
      constructor(fuelType, city, distance) {
        this.fuelType = fuelType;
        this.city = city;
        this.distance = distance;
      }
    }
    
    module.exports.UserFuelInformation = UserFuelInformation;
    ```
### Create management class for dialog bot
- Create a new folder called `bots` in your root direcoty
- Create a new file `dialogBot.js` within this new folder
- The file will contain a `DialogBot` class inherited from `ActivityHandler`. The main task is to forward the activities of the user to the dialog. Additionally logs are generated here to simplify maintainance.

    ```javascript
    const { ActivityHandler } = require('botbuilder');

    class DialogBot extends ActivityHandler {
        /**
         *
         * @param {ConversationState} conversationState
         * @param {UserState} userState
         * @param {Dialog} dialog
         * @param {any} logger object for logging events, defaults to console if none is provided
         */
        constructor(conversationState, userState, dialog, logger) {
            super();
            if (!conversationState) throw new Error('[DialogBot]: Missing parameter. conversationState is required');
            if (!userState) throw new Error('[DialogBot]: Missing parameter. userState is required');
            if (!dialog) throw new Error('[DialogBot]: Missing parameter. dialog is required');
            if (!logger) {
                logger = console;
                logger.log('[DialogBot]: logger not passed in, defaulting to console');
            }

            this.conversationState = conversationState;
            this.userState = userState;
            this.dialog = dialog;
            this.logger = logger;
            this.dialogState = this.conversationState.createProperty('DialogState');

            this.onMessage(async (context, next) => {
                this.logger.log('Running dialog with Message Activity.');
                this.logger.log(this.dialogState);
                this.logger.log(context);  
                // Run the Dialog with the new message Activity.
                await this.dialog.run(context, this.dialogState);

                await next();
            });

            this.onDialog(async (context, next) => {
                // Save any state changes. The load happened during the execution of the Dialog.
                await this.conversationState.saveChanges(context, false);
                await this.userState.saveChanges(context, false);
                await next();
            });
        }
    }

    module.exports.DialogBot = DialogBot;
    ```
### Add fuel dialog class
- Create a new folder called `dialogs` in your root direcoty
- Create a new file `fuelDialog.js` within this new folder
- This class will contain the main code for the dialog sequence
- Some elements have to be imported from the `botbuilder-dialogs` module. These include prompts of various types and the construct of the waterfall dialog.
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
    module.exports.FuelDialog = FuelDialog;
    ```
- Implement `run `method (within FuelDialog). This method is the entry point for every message a user sends.
    ```javascript
        /**
         * The run method handles the incoming activity (in the form of a TurnContext) and passes it through the dialog system.
         * If no dialog is active, it will start the default dialog.
         * @param {*} turnContext
         * @param {*} accessor
         */
        async run(turnContext, accessor) {
            const dialogSet = new DialogSet(accessor);
            dialogSet.add(this);

            const dialogContext = await dialogSet.createContext(turnContext);
            const results = await dialogContext.continueDialog();
            if (results.status === DialogTurnStatus.empty) {
            await dialogContext.beginDialog(this.id);
            }
        }
    ```
- Implement `fuelTypeStep` method. It is the first step of the dialog sequence. At first the user will be asked for the type of fuel. Therefore three buttons for E5, E10 and Diesel should be displayed.
    ```javascript
    async fuelTypeStep(step) {
            // WaterfallStep always finishes with the end of the Waterfall or with another dialog; here it is a Prompt Dialog.
            // Running a prompt here means the next WaterfallStep will be run when the users response is received.
            return await step.prompt(CHOICE_PROMPT, {
                prompt: 'Please enter fuel type',
                choices: ChoiceFactory.toChoices(['E5', 'E10', 'Diesel'])
            });
        }
    ```
- Implement `cityStep` method. Before asking the user for his location, the value from the step before has to be stored to hold the information.
    ```javascript
    async cityStep(step) {
        step.values.fuelType = step.result.value;
        return await step.prompt(NAME_PROMPT, `Where are you right now?`);
    }
    ```
- Implement `cityConfirmStep` method. The user will be asked if a certain maximum distance is desired. The decision can be made via a `Yes` or a `No` button. 
    ```javascript
        async cityConfirmStep(step) {
            step.values.city = step.result;
  
            // WaterfallStep always finishes with the end of the Waterfall or with another dialog; here it is a Prompt Dialog.
            return await step.prompt(CONFIRM_PROMPT, 'Do you want to specify a maximum distance?', ['Yes', 'No']);
        }
    ```
- Implement `maximumDistanceStep `method. If a user decided to define its custom maximum distance, the bot should ask for this distance and pass the value. If the user clicks `No`a negative value will be passed.
    ```javascript
    async maximumDistanceStep(step) {
        if (step.result) {
            // User said "yes" so we will be prompting for the maximum distance.
            // WaterfallStep always finishes with the end of the Waterfall or with another dialog, here it is a Prompt Dialog.
            const promptOptions = { prompt: 'What is your maximum distance', retryPrompt: 'The value entered must be greater than 0 and less than 150.' };

            return await step.prompt(NUMBER_PROMPT, promptOptions);
        } else {
            // User said "no" so we will skip the next step. Give -1 as the maximum distance.
            return await step.next(-1);
        }
    }
    ```
- Implement `summaryStep` method. This is the last step in our dialog sequence. An object of the data class `UserFuelInformation` will be filled with the information of the user. The maximum distance will be set to 10 if the user decided not to pass a custom value. A reply message with an evaluation can then be sent after this procedure. Now we  temporarily answer with an "empty". In case of an error the sequence is aborted and the user is informed accordingly.
    ```javascript
    async summaryStep(step) {

        if (step.result) {
            step.values.distance = step.result;

            // Get the current profile object from user state.
            const userFuelInformation = await this.userFuelInformation.get(step.context, new UserFuelInformation());

            userFuelInformation.fuelType = step.values.fuelType;
            userFuelInformation.city = step.values.city;
            userFuelInformation.distance = step.values.distance;

            if (userFuelInformation.distance === -1) {
                userFuelInformation.distance = 10;
                await step.context.sendActivity('No maximum distance given.');
            }
            else {
                await step.context.sendActivity(`I have your maximum distance as ${userFuelInformation.distance} km.`);
            }

            const fuelApiResult = await fuelApi.getCheapestGasStation(userFuelInformation.city, userFuelInformation.fuelType.toLowerCase(), userFuelInformation.distance);
            const answer = answerBuilder.fourMostCheapestStations(fuelApiResult, userFuelInformation.fuelType, userFuelInformation.city);

            ; await step.context.sendActivity(answer);
        }
        else {
            await step.context.sendActivity("There was someting wrong with your maximum distance. Please try again");
        }

        // WaterfallStep always finishes with the end of the Waterfall or with another dialog, here it is the end.
        return await step.endDialog();
    }
    ```
- Implement `distancePromptValidator` method. Te number prompt needs this validator to check if the number value given by the user is correct.
    ```javascript
         async distancePromptValidator(promptContext) {
        // This condition is our validation rule. You can also change the value at this point.
        return promptContext.recognized.succeeded && promptContext.recognized.value > 0 && promptContext.recognized.value < 150;
    }
    ```
### Modify index.js
The index file now needs to be modified to use the dialog sequence within the bot. Just replace the old code with this new code here.

    ```javascript

    const restify = require('restify');
    const path = require('path');

    // Import required bot services.
    // See https://aka.ms/bot-services to learn more about the different parts of a bot.
    const { BotFrameworkAdapter, ConversationState, MemoryStorage, UserState } = require('botbuilder');

    // Import our custom bot class that provides a turn handling function.
    const { DialogBot } = require('./bots/dialogBot');
    const { FuelDialog } = require('./dialogs/fuelDialog');


    // Create HTTP server
    const server = restify.createServer();
    server.listen(process.env.port || process.env.PORT || 3978, () => {
        console.log(`\n${ server.name } listening to ${ server.url }`);
    });

    // Create adapter.
    // See https://aka.ms/about-bot-adapter to learn more about .bot file its use and bot configuration.
    const adapter = new BotFrameworkAdapter({
        appId: process.env.microsoftAppID,
        appPassword: process.env.microsoftAppPassword
    });

    // Catch-all for errors.
    adapter.onTurnError = async (context, error) => {
        // This check writes out errors to console log .vs. app insights.
        console.error(`\n [onTurnError]: ${ error }`);
        // Send a message to the user
        await context.sendActivity(`Oops. Something went wrong!`);
            // Clear out state
            await conversationState.delete(context);
    };

    // Define the state store for your bot.
    // See https://aka.ms/about-bot-state to learn more about using MemoryStorage.
    // A bot requires a state storage system to persist the dialog and user state between messages.
    const memoryStorage = new MemoryStorage();

    // Create conversation state with in-memory storage provider.
    const conversationState = new ConversationState(memoryStorage);
    const userState = new UserState(memoryStorage);
 
    // Pass in a logger to the bot. For this sample, the logger is the console, but alternatives such as Application 
    // Insights and Event Hub exist for storing the logs of the bot.
    const logger = console;

    // Create the main dialog.
    const dialog = new FuelDialog(userState, logger);
    const bot = new DialogBot(conversationState, userState, dialog, logger);

    // Listen for incoming requests.
    server.post('/api/messages', (req, res) => {
        adapter.processActivity(req, res, async (context) => {
        // Route the message to the bot's main handler.
        await bot.run(context);
        });
    });
    ```
### First test
Now you can run a first test. Therefore you need to open a terminal in your bot root directory. Execute the command `npm start`. If your bot is listening on port 3978, everything works correct and you can double click on `fuel-bot.bot`file. Microsoft Bot Framework Emulator should open. Now you can go through the dialog. Answer the questions of the bot until your receive the "empty" message. In case of an error you will find more information on the terminal.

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
- Import the fuel API at the declaration section of `fuelDialog.js`. Furthermore the API keys of the JSON file before need to be loaded.
    ```javascript
    const fs = require('fs');

    let rawdata = fs.readFileSync('./fuel-api/apiKeys.json');
    let apiKeys = JSON.parse(rawdata);

    const { FuelApi } = require("../fuel-api");
    const fuelApi = new FuelApi(apiKeys);
    ```
- Call the `getCheapestGasStation` method of the `fuel-api` within `summaryStep` method. The statement needs to be placed above `sendActivity` which still sends an "empty".
    ```javascript
    const fuelApiResult = await fuelApi.getCheapestGasStation(userFuelInformation.city, userFuelInformation.fuelType.toLowerCase(), userFuelInformation.distance);
    ```
- Now repeat the steps of First test. If you get the "empty" message everything works fine.

### Implement an answer builder
- Create a new folder called `answer-builder` in your root direcoty
- Open terminal within this new folder and excute `npm init`
- You will be asked a few questions, answer them as the following:
    ```bash
    package name: (answer-builder)
    version: (1.0.0)
    description: answer builder
    entry point: (index.js)
    test command: echo no tests yet
    git repository: -
    keywords: -
    author: .
    license: (ISC)
- Create a file called `builder.js`
- The file should contain a class `AnswerBuilder` with a method `fourMostCheapestStations`. The method returns an answer sentence according to the paramters of the method. In this case the fuel options of the user.
    ```javascript
    const mostCheapestPhrase = "Here are the top four gas station with the most cheapest price for ";

    class AnswerBuilder{

      fourMostCheapestStations(stationList,type,city){

        let stationListing = "\n";

        stationList.forEach(station => {
            stationListing += station.name;
            stationListing += ", ";
            stationListing += station.street;
            stationListing += " ";
            stationListing += station.houseNumber;
            stationListing += ":\n";
            stationListing += "Price: ";
            stationListing += station.price;
            stationListing += "€\n";         
        });

        return mostCheapestPhrase + type + " in " + this._capitalizeFirstLetter(city) + ":" + stationListing;

    }

       _capitalizeFirstLetter(word)
       {
           return word.charAt(0).toUpperCase() + word.slice(1)
       }

    }

    exports.AnswerBuilder = AnswerBuilder;
    ```
- Create a file called `index.js`. The index is responssible for the export of `AnwerBuilder`.
    ```javascript
    const { AnswerBuilder } = require("./builder");

    exports.AnswerBuilder = AnswerBuilder;
    ```
- Import `AnwerBuilder` at the declaration section of `fuelDialog.js`.
    ```javascript
    const { AnswerBuilder } = require("../answer-builder");
    const answerBuilder = new AnswerBuilder();
    ```
- Call `fourMostCheapestStations` after receiving the result of the fuel API. Write the message into a constant called `answer` and replace the old paramter "empty" of the `sendActivity` method.
    ```javascript
    const answer = answerBuilder.fourMostCheapestStations(fuelApiResult, userFuelInformation.fuelType, userFuelInformation.city);

    await step.context.sendActivity(answer);
    ```
### Finished
Now your bot should work and send the cheapest gasoline prices. To start the bot use `npm start` and open `fuel-bot.bot` file in Microsoft Bot Framework Emulator. 
