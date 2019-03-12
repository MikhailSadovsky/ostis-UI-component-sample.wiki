## Knowledge base files:

**kb/example_code.scs** - defines new ui external language

``example_code <- ui_external_languages;;``

* **Option 1:** This file can be copied to **ostis/ims.ostis.kb**
* **Option 2:** Open existing **ostis/ims.ostis.kb/ui/languages/ui_external_languages.scs** and add new ui external language manually:

``ui_external_languages -> scg_code; scs_code; example_code;;``

**kb/format.scs** - defines new format for external language.

`format_example_json`<br>
`<- sc_node_not_relation;`<br>
`<- format;`<br>
`=> nrel_main_idtf: `<br>
	`[формат примера компонента ПИ (json)] `<br>
	`(* `<br>
	`<- lang_ru;;`<br>
	 `*);`<br>
`=> nrel_main_idtf: `<br>
	`[format of UI component example (json)] `<br>
	`(* `<br>
	`<- lang_en;;`<br>
	`*);`<br>
`=> nrel_mimetype:`<br>
	`[application/json];;`<br>

* **Option 1:** This file can be copied to **ostis/ims.ostis.kb**
* **Option 2:** Open existing **ostis/ims.ostis.kb/to_check/formats.scs** and add new format for external language manually.

Knowldege base should be rebuild after source files update:

``
cd ostis/scripts
``<br>
``
./build_kb.sh
``<br>

## Building files:

* **example/build.json** - defines the list of javascript source files and main component javascript file which will be build in one target file with specified path and name.

* **Gruntfile.js** - used to automatically build component sources into target files and copying resulted files into **ostis/sc-web/client** folder. More common: it is used to configure or define tasks and load Grunt plugins. Grunt is the javascript task runner. More info can be found here: https://gruntjs.com/

System takes javascript files from destination folder (**ostis/sc-web/client**). As far as some updates will be done in javascript source files you should copy new files in **ostis/sc-web/client** folder. It can be done using Grunt:

``
cd ostis/sc-web
``<br>
``
grunt build
``<br>

## **Important development note:**

Watch task can be run for Grunt using:

``
cd ostis/sc-web
``<br>
``
grunt
``<br>

In such case Grunt will update the destination files automatically on the fly. Use this command before ostis-system start. No sc-web restart needed then to apply javascript/css changes.

## Source files:

* **example.component\src\components\example\src\example-common.js** - defines component namespace.;
* **example.component\src\components\example\src\example-component.js** - main component source file. <br>Defines component external language and format. <br>Defines component listeners and functions to be executed on component update. <br>Defines component draw window which will be shown on choosing component external language.
* **example.component\src\components\example\src\example-paintPanel.js** - defines view of paint panel in scope of component draw window.


