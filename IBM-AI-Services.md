The Official TJBot Recipes use IBM AI services to bring TJ Bot to life. Before you can play with the recipes, you will need an IBM Cloud account, an AI service instance, and your service credentials, API Key and URL.

 > IBM tutorials for the AI services featured in our Official Recipes: 
>* [IBM Text to Speech](https://cloud.ibm.com/docs/text-to-speech?topic=text-to-speech-gettingStarted#getting-started-before-you-begin-cloud)
>* [IBM Speech to Text](https://cloud.ibm.com/docs/speech-to-text?topic=speech-to-text-gettingStarted)
>* [Watsonx Assistant](https://cloud.ibm.com/docs/watson-assistant?topic=watson-assistant-getting-started)
>* [watsonx.ai](https://dataplatform.cloud.ibm.com/docs/content/wsj/getting-started/signup-wx.html?context=wx&audience=wdp)

## Sign up for an IBM Cloud Account

Go to cloud.ibm.com/registration to sign up for an account.

> For detailed instructions follow the [Setting up your IBM Cloud account](https://cloud.ibm.com/docs/account?topic=account-account-getting-started) tutorial.

## Create an Instance of the AI Service
AI services are provisioned through the IBM Cloud Catalog.


##### 1. On your IBM Cloud dashboard navigation bar click on Catalog.

<img alt="Graphical user interface, application Description automatically
generated" src="images/WSImages/media/image3.png" />

##### 2. Select the service.
##### 3. Read and agree to the terms and conditions of the license agreement.
##### 4. Click create.

> 🚨 Be sure to select the free Lite plan

# Authenticate to your service instance

##### 1. In the recipe folder copy the 'ibm-credentials.sample.env' and rename it to 'ibm-credentials.env'.
- In visual studio code, copy the 'ibm-credentials.sample.env' file and rename it to 'ibm-credentals.sample.env'.
<img alt="ibm-credentials.env rename example" src="images/ibm-credentials.env rename example.png">
- In the CLI, make sure you are in the directory for the recipe you are trying to run, e.g. '~/Desktop/tjbot/conversation_watsonxai', and run the following command:
`$ cp ibm-credentials.sample.env ibm-credentials.env`.


##### 2. In IBM Cloud view the manage page for the service instance:
- If you are on the Getting started page for your service instance, click the Manage entry in the list of topics. 
- If you are on the Resource list page, expand the AI / Machine Learning grouping in the Name column, and click the name of your service instance.

##### 3. On the Manage page, click Show Credentials in the Credentials box.

##### 4. Copy the API Key and URL values for the service instance and paste them into the 'ibm-credentials.env file'.

