If you an encounter an error, it may be useful to generate a log file.

To  do so, go to Archi's preferences (Edit menu -> Preferences) and select the "form plugin" option. If this section does not exist, the plugin is not recognized by Archi and you may need to reinstall it (please refer to [installation page](https://github.com/archi-contribs/form-plugin/wiki/Plugin-installation)).

"**Simple**" and "**Expert**" debugging modes are available:
* Simple mode

In this mode, you only have to select the level of details you require and the log file name. The logs are then sent to the console and to the log file you selected.

**Please be aware that debug and trace levels may have a performance impact on the plugin.**

![simple mode logger](https://cloud.githubusercontent.com/assets/9281982/25044294/3d4cda0c-2126-11e7-9fc7-4a01f0472148.png)

* Expert mode

The Expert mode let you pilot Log4j. You may create and parameter as many appenders as you wish.
Please note that this mode requires Log4j knowledge, so please use "simple" mode you've never used Log4j. 


![expert mode logger](https://cloud.githubusercontent.com/assets/9281982/25044295/3f4e303a-2126-11e7-8234-0c0ce3521d21.png)