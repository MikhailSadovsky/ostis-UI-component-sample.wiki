## Knowledge base files:

* **example_code.scs** - defines new ui external language

``example_code <- ui_external_languages;;``

* **format.scs** - defines new format for external language.

``format_example_json``<br>
``<- sc_node_not_relation;``<br>
``<- format;``

## Scripting and building files:

* **example.component\src\components\example\build.json** - defines the list of javascript source files and main component javascript file which will be build in one target file with specified path and name.

* **example.component\src\build_components.py** - python build script, which builds target javascript file specified in **example.component\src\components\example\build.json** and copy it into **example.component\client\static** folder. <br>
To run the python script following command can be executed:<br>
``python build_components.py -i -a``
* **update_component.sh** - script for executing **example.component\src\build_components.py** and copying resulted javascript file into **ostis/sc-web/client** folder.

## Source files:

* **example.component\src\components\example\src\example-common.js** - defines component namespace.;
* **example.component\src\components\example\src\example-component.js** - main component source file. <br>Defines component external language and format. <br>Defines component listeners and functions to be executed on component update. <br>Defines component draw window which will be shown on choosing component external language;
* **example.component\src\components\example\src\example-paintPanel.js** - defines view of paint panel in scope of component draw window.


