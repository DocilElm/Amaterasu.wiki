# How to migrate vigilance settings
* do note that this is mostly for developers as a one-time do type of thing
it isn't meant for the normal user since the defaultSettings.json is created by this
which will let you just use that for other users

## How it works
i'm going to assume you're smart enough to know how to open your vigilance module's ``index``
* Once inside the ``index`` in line 1 you're going to add the following code
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/04a39c43-12b9-44d5-934f-7df961c0f21e)
* The code ``import { convertToJSON } from "../Amaterasu/core/VigilanceSettings"``
* After that's done head to line 162
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/be5ea382-57cd-4860-b92d-0ef2bc6fd233)
* Then press enter and paste the following code
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/5ebf3778-fc21-4b14-856c-c53d93fcd33b)
* The code ``convertToJSON(instance.__proto__.__config_props__, instance.__proto__.__config_functions__, moduleName, false, "Doc")``
* Do note that the last 2 params are not necessary but it is better to have them there otherwise it'll try to create a json file on every single one of your modules that uses vigilance
* ! The ``"Doc"`` part is the module name that you want to convert the config from
* Now that you've done all of the steps you can ``/ct load`` and it'll create the json file in a default path ``<YourModuleName>/data/defaultSettings.json``
