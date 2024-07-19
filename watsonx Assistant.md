To have a conversation with TJBot, after [creating the Watsonx Assistant service](./IBM-AI-Services.md), you will need to create your first assistant and upload the [tjbot-skill-sample.json](https://github.com/ibmtjbot/tjbot/recipes/conversation_watsonxassistant).

# Create your Watsonx Assistant

##### 1. Click Manage on the left hand side.

- If you are on the Getting started page for your service instance, click the Manage entry in the list of topics. 
- If you are on the Resource list page, expand the AI / Machine Learning grouping in the Name column, and click the name of your service instance.

##### 2. Click Launch Watson Assistant.

<img alt="Graphical user interface, application Description automatically generated" src="images/WSImages/media/image27.png"/>

##### 3. Enter Assistant name, tjbot-skill-sample, and click Next.

<img alt="Graphical user interface, application, Teams Description automatically generated" src="images/WSImages/media/image29.png"/>

##### 4. Personalize your assistant and click Create.

<img alt="Graphical user interface, application, Teams Description automatically generated" src="images/WSImages/media/image30.png"/>

<img alt="Graphical user interface, application, Teams Description automatically generated" src="images/WSImages/media/image33.png"/>

<img alt="Graphical user interface, application, Teams Description automatically generated" src="images/WSImages/media/image34.png"/>

# Activate the TJ Bot dialog
For the Official Watsonx Assistant recipe, you will need to activate the dialog and migrate the existing skills.

> IBM tutorial: [Activating dialog and migrating skills](https://cloud.ibm.com/docs/watson-assistant?topic=watson-assistant-activate-dialog)

##### 1. When you get to the step to Upload / Download use the tjbot-skill-sample.json from
https://github.com/ibmtjbot/tjbot/recipes/conversation_watsonxassistant


<img alt="Graphical user interface, application, Teams Description automatically generated" src="images/WSImages/media/image40.png"/>

##### 2. Click on the Workspaces to see what you created. A conversation is made up of Intents, Entities, and Dialog.

# Access and save your Assistant ID and Assisant name
To let TJ Bot know which assistant to communicate with, you will need to save your Assistant ID and Assistant name to the tjbot-skill-sample.json file on the Raspberry Pi.

##### 1. Go to Assistant settings.

##### 2. Under the details section is the Assistant ID and Assistnant name.

<img alt="Graphical user interface, application, Teams Description automatically generated" src="images/WSImages/media/image41.png" />

##### 3. Make sure the "name" in the /home/pi/Desktop/Project-TJ file matches the Assistant name in IBM Cloud.

##### 4. If the name is not the same, change the "Assistant name" in IBM Cloud, e.g .to "tjbot-skill-sample".  