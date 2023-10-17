Recipes are step by step instructions to help you connect your TJBot to IBM Watson and AI services.

The recipes are designed to be run on a Raspberry Pi. You can either run one of our sample recipes below, or create your own recipe that brings your ideas to life using AI!

### [Speech to Text](https://github.com/ibmtjbot/tjbot/tree/main/recipes/speech_to_text)
>:mega: Use your voice to control TJBot's LED

This receipe lets you control the [8mm NeoPixel RGB led](https://www.adafruit.com/products/1734) using voice commands. It uses the [Speech to Text](https://www.ibm.com/products/speech-to-text) service, you can view the API documentation [here](https://cloud.ibm.com/apidocs/speech-to-text).

[![link to a full video for use voice to control LED](https://img.youtube.com/vi/Wvnh7ie3D6o/0.jpg)](https://www.youtube.com/watch?v=Wvnh7ie3D6o)

>:exclamation: As of August 2023, all previous-generation models are now discontinued from the service. New clients must now only use the [next-generation models](https://cloud.ibm.com/docs/speech-to-text?topic=speech-to-text-models-ng). We are looking into how any changes effect the recipe and hope to have a fix soon.

### [Sentiment Analysis](https://github.com/ibmtjbot/tjbot/tree/main/recipes/sentiment_analysis)
>:laughing: :sob: :rage: Make TJBot respond to emotions

This recipe shines TJBot's [8mm NeoPixel RGB LED](https://www.adafruit.com/products/1734) different colors based on the emotions present in Twitter for a given keyword. It uses [Natural Language Understanding (NLU)](https://www.ibm.com/products/natural-language-understanding) and the [Twitter API](https://dev.twitter.com/overview/api). View the NLU API documentation [here](https://cloud.ibm.com/apidocs/natural-language-understanding).

>:warning: Twitter no longer offers free API keys, we are working on updating this recipe to use a different data source.

>:exclamation: As of June 2023, IBM no longer supports NLU. We are looking into how any changes effect the recipe and hope to have a fix soon.

<img src="./images/sentiment.png" width="50%">

### [Conversation](https://github.com/ibmtjbot/tjbot/tree/main/recipes/conversation)
>:robot: :microphone: Build a talking robot

This recipe demonstrates how to use the [Speech to Text](https://www.ibm.com/watson/services/speech-to-text/), [Text to Speech](https://www.ibm.com/products/text-to-speech/), and [Watson Assistant](https://www.ibm.com/products/watsonx-assistant) services to build a talking chatbot. View the Text to Speech API documentation [here](https://cloud.ibm.com/apidocs/text-to-speech) and the Watson Assistant documentation [here](https://cloud.ibm.com/docs/watson-assistant?topic=watson-assistant-welcome-new-assistant).

<img src="./images/conversation.png" width="50%">

### [Translator](https://github.com/ibmtjbot/tjbot/tree/main/recipes/translator)
>:brazil: :mexico: :canada: :mexico: 🇺🇸 Learn another language with TJBot!

This recipe demonstrates how to use the [Language Translator](https://cloud.ibm.com/apidocs/language-translator), [Speech to Text](https://www.ibm.com/products/speech-to-text), and [Text to Speech](https://cloud.ibm.com/apidocs/text-to-speech) services to build a robot translator.

>:exclamation: As of June 2023, IBM no longer supports Language Translator and only existing customers will be able to access the product. We are looking into how any changes effect the recipe and hope to have a fix soon.

## Community Recipes
Check out the [TJBot Community Recipes](https://github.com/ibmtjbot/tjbot/wiki/Community-Recipes) created by members of our community.

## Contributing Your Own Recipes
TJBot is an open source project designed to make it fun and easy to interact with Artificial Intelligence.

If you would like your own recipe included in our [community recipes](https://github.com/ibmtjbot/tjbot/wiki/Community-Recipes) list, please [open an issue](https://github.com/ibmtjbot/tjbot/issues) and provide a link to your repository and a demo video.

For guidelines on contributing to the TJBot project, please refer to the [contribution guide](https://github.com/ibmtjbot/tjbot/blob/main/CONTRIBUTING.md).

We can't wait to see what you make with TJBot!
