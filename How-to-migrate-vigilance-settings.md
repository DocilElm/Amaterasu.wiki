# How to migrate vigilance settings
* [Source code](https://github.com/DocilElm/Amaterasu/blob/main/core/VigilanceSettings.js)

> [!WARNING]
> The `imports` do not go to the correct path if a different `configPath` was set.<br> Please make sure that this is correct if you're experiencing issues.

> [!NOTE]
> THIS HAS TO BE INSIDE THE VIGILANCE MODULE `index.js` NOT YOUR MODULE'S `index.js`

## How it works
i'm going to assume you're smart enough to know how to open your vigilance module's ``index``
* Once inside the ``index`` in line 1 you're going to add the following code
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/9c033427-413c-489f-8479-504ae37f3646)
* The code: ``import { convertToAmaterasu } from "../Amaterasu/core/VigilanceSettings"``
* After that's done head to line 162
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/be5ea382-57cd-4860-b92d-0ef2bc6fd233)
* Then press enter and paste the following code
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/005f1687-634f-4173-a3cc-e55ceda11e7b)
* The code: ``convertToAmaterasu(instance, moduleName, "Doc")``

* Take a look at the source code's jsdocs so you can see what other params you can pass in

* ! The ``"Doc"`` part is the module name that you want to convert the config from
* Do note that it uses this as your module name so if you have any ``/`` you'd have to add that into it
* ![image](https://github.com/DocilElm/Amaterasu/assets/65479309/3e218617-cb88-4ff3-b249-e9f14de7dec9)
* Now that you've done all of the steps you can ``/ct load`` and it'll create the `js` file in the specified path. default path being: ``<YourModuleName>/data/config.js``
* Personally i like to comment out the code in vigilance index once i'm done with these steps.

## Current Issues
* Doesn't save default settings from vigilance instead it creates new ones not based off of your vigilance ones
* Doesn't take the button functions from vigilance