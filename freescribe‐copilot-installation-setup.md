[Freescribe-Copilot Repo](https://github.com/ClinicianFOCUS/freescribe-copilot)

[Here is the link to the installation video🎦](https://stuconestogacon-my.sharepoint.com/:v:/g/personal/egarcia_conestogac_on_ca/ES7IkEGIczlPjrtxSG4fP_gBbZQXBciD_oF8CTIBZf8mYQ?e=ST3any)

_All of these are done in VSCode & Chrome_

1. Go to the freescribe-copilot repository https://github.com/ClinicianFOCUS/freescribe-copilot
2. Scroll down to the very end of the page until you get to the **Prerequisites** section; Follow the instructions found there.


## Build
_Make sure the prerequisites are installed and running before running the extension_

1. Clone the repository git clone https://github.com/ClinicianFOCUS/freescribe-copilot
2. Open a New Window in VSCode then Open Folder and navigate to the freescribe-copilot folder.
3. Open the terminal
4. Install the dependencies needed by running the command:
```npm install```
5. Build and run the web plugin by running the command:
```npm run dev```


## Running the Web Plugin/Extension
_These instructions are done in the Chrome browser_

1. On the top-right corner of the page, click on the 3 dots
2. The click on _Extensions_-> _Manage Extensions_
3. On the top-right corner, turn on _Developer mode_
4. Click on _Load unpacked_
5. Navigate to the folder freescribe-copilot -> dist, then Select Folder
6. It should automatically open a new tab with the information about the web plugin.
7. On the top-right corner, click on the _Extensions_ then _Freescribe_. 
8. Feel Free to explore the web plugin!


## Configuration
1. Run the freescribe-copilot plugin
2. Click on _Configuration_; it should open a new tab

### Using Transcription Server
1. If you DONT want to use Local Transcription, turn it off
2. Use this URL for the Transcription Server URL: https://localhost:2224/whisperaudio
3. Get the Server API Key from the docker logs of the "speech-container" Container (use the most recent one)

### Using LLM Server
1. If you DONT want to use Local LLM, turn it off
2. Use this URL for the LLM Server URL: https://localhost:3334/v1
3. Get the Server API Key from the docker logs of the "authentication-ollama" container under the local-llm-container (use the most recent one)

## Restarting the Web Plugin/Extension (In 
_When you save changes in the confuguration, it would ask you to restart the plugin/extension_

1. Navigate to the Extensions -> Manage Extensions
2. In the freescribe-copilot plugin, there should be a switch beside the Reset button
3. Turn off the switch, then turn it on - it will restart the plugin/extension.