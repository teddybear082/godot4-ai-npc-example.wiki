# Advanced User Options

There are three basic components of using the example project: 

* Speech to text, translating the microphone input to text that can be used to prompt the AI for a response

* "AI brain", generating the AI responses to the user

* Text to speech, translating the written AI response to speech

This wiki page describes each and advanced options available to the user, as well as the overall structure of the config file that comes with the program.

## Config file explained

The config file allows you to fine tune the experience, by setting your API keys, selecting which speech to text, ai brain and text to speech option to use, and setting the parameters of those options.  This allows a "bring your own key" model.

The config file will look something like this fresh after downloading:

![configfilescreenshot](https://github.com/teddybear082/godot4-ai-npc-example/assets/87204721/464a6603-8025-4dab-89e5-033ca9349b46)

The "[api_keys]" section is where you put the API keys you get from the services you want to use. You don't have to put in keys for a service if you don't want to use it.

### Wit.ai API Key

You can get a wit.ai key ["Server Access Token"] by going to Wit.ai, creating an account, creating a new app, and going to settings to get the token.  Insert the key in the "wit_ai_token" field in the quotes.

### GPT / Whisper API Key (Open AI)

You can get an OpenAI API Key, which can be used for GPTTurbo or Whisper, by going to openai.com and creating a paid account.  NOTE: You cannot use a monthly ChatGPT subscription for this, that only allows you certain ChatGPT benefits.  You need the API key that is generated for developers who use OpenAI's API, not just the chat interface.

Insert the key into "gpt_3.5_turbo_api_key" field and "whisper_api_key" in the quotes.

### Eleven Labs API Key

You can get an eleven labs api key by going to elevenlabs.com. Insert it in eleven_labs_api_key in the quotes.  Note you will also have to either grab the character code for a premade character, or generate your own character voice and copy the code to "eleven_labs_character_code" in the quotes.

### Convai API key

The convai API key can be obtained from convai.com.  Like with Eleven, you need to either use one of the premade characters, create your own, or use the one provided (untested) in the example file, and put the character id for that character in the convai_character_id field in the quotes.  Put the convai API key in the entry for convai_api_key in the quotes.


The options are explained in more detail below.

## Speech to text options

You have the following Speech to Text Options:


## AI Brain options

You have the following AI Brain Options:



## Text to speech options

You have the following Text to Speech Options: