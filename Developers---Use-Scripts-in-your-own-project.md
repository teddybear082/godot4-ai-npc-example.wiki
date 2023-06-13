# Developers - Use Scripts in your Own Project

While not perfect, this demo repo is structured with the intent that you will be able to drag and drop useful features into your own project or game without too much hassle.  I would not advise using so many options together in a real final project, this is just to demo all the various capabilities.  Rather, you would choose the speech to text, AI brain, and text to speech options that made the most sense to your for your project and stick with those.

The core code you may want to use is probably going to be in the addons folder.  Those are not true "addons" in terms of plugins.  You don't need to activate or install anything to turn them on.  Just drag and drop the relevant folder into your own project's addon's folder and use the scenes/scripts included.

## Addons included

The addons included here that are unique to the project are:

* **godot-convAI**  - this folder contains scripts to query convai.com's HTTP API for different purposes.  You can use convai's character endpoint to use a character you create on the convai website as the AI brain and use the voice of the character, you can use a different voice provided by another service, or you can query convai's standalone text to speech endpoing to just use that service with a different model for the AI brain.  There is code included for convai's speech to text flow with the character endpoing (that is, initiating the whole stream with voice from the user) but it presently does not work.  Maybe someday!  Convai has a generous free tier as of this writing, and the quality is very good!

* **godot-elevenlabs-tts**  - this folder contains scripts to query elevenlabs.com's HTTP API for AI generated voice.  It is simple, it sends a prompt to Eleven and gets the speech back as a voice file.  One known issue is that it needs some more work to queue the HTTP requests, otherwise while it is busy it will reject more prompts.  This is not a problem with a service that sends one big prompt to eleven labs.  But if the service sends text back in a streaming format, it could be a problem without building a system to queue the requests somehow.

* **godot-gpt-35-turbo**- this folder contains scripts to query OpenAI's GPT-3.5-Turbo chat endpoint for AI generated character responses.  Basic functionality is included to send a system message and sample prompts to reinforce a character to gpt-turbo with each prompt.  Basic functionality is also included to allow summarization of a designated number of prior prompts to encourage some limited "memory" during a given session.

* **godot-local-whisper** - this folder contains scripts to run a whisper.cpp local release "main.exe" file which is located in either the user directory or executable directory.  No API or web interaction is required.  You need to have a whisper.cpp local release installed at that directory for this to work as well as a whisper.cpp compatible model.  The release in this repo combined with this code provies an example of using the "ggml-model-whisper-base.en-q5_1.bin" model for speech generation.  Make sure you move the main.exe, model.bin you are using, SDL2.dll, and whisper.dll that come in one of the windows whisper.cpp releases to use this code.  Note that this will not run on android devices, only windows.

* **godot-whisper** - this folder contains scripts to call OpenAI's online whisper HTTP API, which does require internet and requires a paid API key.  It is simple, it sends a prompt and gets the speech back as a voice file.

* **godot-witai** - this folder contains scripts to call Wit.ai's (Meta's) HTTP API's for speech to text and text to speech. This service is free but it does require a Server Token to use.  One known issue is that wit has a very short limit on prompt size for its text to speech (around 250 characters).  The script contains basic code to try to split up a provided prompt into sentences and feed each one to wit.ai separately as a result.  But the problem is that each of those requests could return at different times resulting in out of order speech.  You will need to implement some sort of queueing system or some other solution to use this in a final product.

* **GPT4All** = this folder contains scripts to execute a local install of gpt4all, specifically the side project by kuvaus, found here: https://github.com/kuvaus/LlamaGPTJ-chat.  It is currently running the 1.6 release.  It calls OS.execute to run the chat.exe provided by the kuvaus release, and also refers to a large language model file, json file, and prompt template.  Samples are provided in the release on this repo.  You can use any GPT4All compatible model, you just need to change the code to reference the model you want to use.  The code assumes these components - the kuvaus chat.exe, gpt4all.json, language model file, and prompt template - are in either the user directory (for the editor) or executable directory (when running a release) or in an android accessible directory for the app.  More info about the json options are available on the kuvaus repo.  Model information is available on the GPT4All website, GPT4all.io.  Prompt templates will depend on the model you choose, you need to test and research the best way to prompt a given model for the results you want.  This folder also now contains scripts to call GPT4All's local "server mode," which alternatively requires downloading GPT4All and running it manually in server mode in the background.  The server mode emulates OpenAI's chat API.

* **godot-VASynth** - this folder contains a script to execute text to speech using a locally installed XVASynth (from Steam or Nexus mods) using calls to the API of XVASynth's currently rather undocumented headless server mode.  This requires that XVASynth be installed with at least one compatible v3 voice model in the normal location for voice models in the program.  PCVR and Windows only.  The script includes functionality to create and run an automatic .bat file to start the server based on the user entering a path to the model that will be used for the speech.


* **godot-httpfilepost** - this code was originally created by another use, credited in the file.  This code extends httprequest and allows sending of multipart/form-data requests containing files to HTTP API endpoints.  In this example project, the convai speech to text (not presently working, but still) and whisper APIs require sending requests by multipart/form-data, which is not an included default option in httprequest nodes.  You can and should edit this file to define your own boundary that would work for the type of code your project is running.


## Other potentially useful code

This repo includes other example code which you would NOT use as is but is just provided as an example.

* godot-ai-npc-controller.gd - This provides an example of how you might connect the signals between various API's in the speech-to-text, ai-response, text-to-speech stream.  This is found in the scripts folder.

* npc_interaction_area.gd - this provides an example of creating an area on a 3D object that can interact with XR Tools' pointer function.  Note the area it is attached to has to set the proper layer to match the mask on the pointer.

