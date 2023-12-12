# How to migrate vigilance settings
* do note that this is mostly for developers as a one-time do type of thing
it isn't meant for the normal user since the defaultSettings.json is created by this
which will let you just use that for other users
* [Source code](https://github.com/DocilElm/Amaterasu/blob/main/Amaterasu/core/VigilanceSettings.js) Comments might be outdated but you can still understand what the function does

## How it works
i'm going to assume you're smart enough to know how to open your vigilance module's ``index``
* Once inside the ``index`` in line 1 you're going to add the following code
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/e9b830df-998f-41f0-9383-d15a8c39b952)
* The code ``import { convertToJSON } from "../Amaterasu/core/VigilanceSettings"``
* After that's done head to line 162
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/be5ea382-57cd-4860-b92d-0ef2bc6fd233)
* Then press enter and paste the following code
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/2cdb5bb2-6f57-45ab-87fd-69a1828f523d)
* The code ``convertToJSON(instance, moduleName, false, "Doc")``
* Do note that the last 2 params are not necessary but it is better to have them there otherwise it'll try to create a json file on every single one of your modules that uses vigilance
* ! The ``"Doc"`` part is the module name that you want to convert the config from
* Do note that it uses this as your module name so if you have any ``/`` you'd have to add that into it
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/3e218617-cb88-4ff3-b249-e9f14de7dec9)
* Now that you've done all of the steps you can ``/ct load`` and it'll create the json file in a default path ``<YourModuleName>/data/defaultSettings.json``

## Current Issues
* This currently only supports a limited amount of config types from vigilance
  * Switch, Text Input, Slider, Decimal Slider, Selector, Color Picker & Button
* Although it might not seem like a big deal at the current state of this module you'd have to manually add the functions for each one of the buttons which might get annoying
* Dosen't save default settings from vigilance instead it creates new ones not based off of your vigilance ones
* ~Dosen't have a search bar~