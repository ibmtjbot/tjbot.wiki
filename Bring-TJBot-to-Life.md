
## Bootstrap TJBot
The first step to bringing TJBot to life is to install its software dependencies. We've created a bootstrap script that automates this process.

> 🚀 [Follow these instructions](https://github.com/ibmtjbot/tjbot/tree/main/bootstrap) to run the bootstrap script.

## Run Hardware Tests
Test that your TJBot's hardware is working properly.

> 🚀 [Follow these instructions](https://github.com/ibmtjbot/tjbot/tree/main/tests) to run the hardware tests.

## Create IBM AI Services
In order to run TJBot's recipes, you'll need to create instances of various IBM AI services and obtain credentials for them (known as API keys). You can obtain these credentials as follows:

1. [Sign up for a free IBM Cloud account](https://cloud.ibm.com) if you do not have one already.
2. [Log in to IBM Cloud](https://cloud.ibm.com) and create instances of the AI services you plan to use. Click "Create resource" to open the the Catalog. Then, click "AI / Machine Learning" in the left sidebar to show the AI services. The services used by TJBot are:
    - watsonx Assistant
    - Speech to Text
    - Text to Speech
3. For each of the above services, click on its tile to open the page where you create an instance of the service. We recommend sticking with the "Lite" tier, but if you would like, you can also upgrade to a paid plan. Agree to the license terms and click the "Create" button on the bottom right of the page to create an instance of the service.
4. After the service has been created, you will see a page with details about your service instance. Click the "Download" link in the "Credentials" section of the page, which will download the service credentials to a file named `ibm-credentials.env`.

> 💡 Note: If you download credential files from multiple services, you can open them all up in a text editor and combine their contents into a single file named `ibm-credentials.env`.

5. Copy the `ibm-credentials.env` file to the folders of the recipes you wish to use.

## Play!
Take a look at our [official recipes](https://github.com/ibmtjbot/tjbot/blob/main/recipes) to bring TJBot to life!
