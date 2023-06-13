# Advanced User Options

There are three basic components of using the example project: 

* Speech to text, translating the microphone input to text that can be used to prompt the AI for a response

* "AI brain", generating the AI responses to the user

* Text to speech, translating the written AI response to speech

This wiki page describes each and advanced options available to the user, as well as the overall structure of the config file that comes with the program.

## Config file explained

The config file allows you to fine tune the experience, by setting your API keys, selecting which speech to text, ai brain and text to speech option to use, and setting the parameters of those options.  This allows a "bring your own key" model.  

**If you're using Quest standalone**, after you input your revised options for the config file on your PC, you will need to use Sidequest's feature to download files onto your quest, naviage to android --> data --> godotainpc --> files --> documents and drag and drop the revised config file there.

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


The other config options are explained in more detail below.

## Speech to text options

You have the following Speech to Text Options:

* Wit (0)
* Convai (1) - Not presently working due to a bug.
* Whisper Online API (2)
* Whisper.cpp (local, no API key required, only works on PCVR) (3)

The numbers above correspond to what you put into the "ai_npc_stt_choice" field in the config file.  So, for example, that line would read "ai_npc_controller_stt_choice=3" for using whisper.cpp and it would read "ai_npc_controller_stt_choice=0" for using wit.ai.


## AI Brain options

You have the following AI Brain Options:

* Convai (0)
* GPT-3.5-Turbo (1)
* GPT4All (local, no API key required, only works on PCVR) (2)

The numbers above correspond to what you put into the "ai_npc_controller_ai_brain_choice" field in the config file.  So, for example, that line would read ai_npc_controller_ai_brain_choice=2 for GPT4All and it would read ai_npc_controller_ai_brain_choice=0 for Convai.

You also have the following more refined options:

**For GPT-3.5-Turbo:**

gpt_temperature - set the value with a floating number between 0 and 1.  Do not use quotes for this one, its a number.  The higher the more creative but "off topic" the responses will be.  Default is 0.5.

gpt_npc_background_directions - this is the string that is sent as a "system instruction" to GPT.  Think of it as a short backstory of your character.  An example is provided for a robot factory worker.  Put what you want here in the quotes.

gpt_sample_npc_question - This is a sample question that reinforces your character and is sent with your prompt.  An example is provided for a robot factory worker.  Put what you want here in the quotes.

gpt_sample_npc_response - This is a sample response to the question above to reinforce your character and is sent with your prompt.  An example is provided for a robot factory worker.  Put what you want here in the quotes.

**For GPT-4-All (PCVR only):**

gpt4all_model_name - the default is ggml-gpt4all-j-v1.3-groovy.bin. You can get different compatible models on gpt4all's website, gpt4all.io.  Put any downloaded models into the same directory as your executable file.  Then, put the name of the model in this field in quotes.

Changing other gpt4all options:

You can also directly edit the gpt4all.json and example_prompt.txt file that comes with the release.  You can experiment with different settings and prompts this way.

**For Convai**

You can make different characters on convai's website with different voices, and then copy the character id to the convai_character_id field in quotes to try out your different characters.

## Text to speech options

You have the following Text to Speech Options:

* Godot (0) - uses Windows Text to Speech, PCVR only, need to have English Text to Speech installed.

* Eleven Labs (1) - Uses voices at ElevenLabs.com that you have created

* Convai (2) - Uses either standalone speech option (see below) if not using Convai as the AI Brain, or uses the voice you have associated with your Convai character if using Convai as the AI Brain.

* Wit (3) - Uses Wit.ai's voice options

* XVASynth (4) - Uses XVASynth's headless server mode to produce text to speech using your chosen voice.  You need to have XVASynth installed from Steam or NexusMods, and at least one v3 compatible voice in the normal place where voice models are stored.  You then insert the voice model path into the config file where indicated (see below).  Only works on PCVR and Windows.

The numbers above correspond to what you put into the "ai_npc_controller_tts_choice" field in the config file.  So, for example, that line would read ai_npc_controller_tts_choice=2 for Convai Text to Speech and it would read ai_npc_controller_tts_choice=0 for Godot native / Windows native text to speech.

You also have the following more detailed options for text to speech:

**Convai**

convai_standalone_tts_voice - here you can choose a string of one of the strings shown on Convai's website for voices if you are using Convai as the voice without using Convai as the AI brain.  Enter your option in quotes, example: convai_standalone_tts_voice="WUMale 1".

**Wit.ai**

wit_ai_tts_voice - here you can choose a string of one of the available voices shown on Wit.ai's website for text to speech.  Enter your option in quotes, example: wit_ai_tts_voice="Vampire"

var wit_ai_tts_speed - here you can enter the speed the wit.ai voice talks at from 0-100.  Enter it as a plain number, not in quotes.  Example: wit_ai_tts_speed=90

var wit_ai_tts_pitch - here you can enter the pitch of the wit.ai voice talks at from 0-100.  Enter it as a plain number, not in quotes.  Example: wit_ai_tts_pitch=100

**XVASynth**

xVASynth_model_path - here you can enter the path to your v3 compatible voice model where XVASynth expects those models to be installed normally. 
 You must install in the normal model location so that the program can use the path to create an automatic .bat file to run server mode for XVASynth. 
 _Example:_ xVASynth_model_path="D:/DExtraSteamGames/steamapps/common/xVASynth/resources/app/models/other/x_italianplumber"
