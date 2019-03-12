# Component integration into ostis-system

## Precondition: ostis system should be installed

### ostis-system installation steps if it haven't been installed yet:
``
git clone https://github.com/ShunkevichDV/ostis.git
``<br>
``
cd ostis/scripts
``<br>
``
./prepare.sh
``

## Component integration

* Clone repository:
``
git clone https://github.com/MikhailSadovsky/ostis-UI-component-sample.git
``
* Copy **example** folder into **ostis/sc-web/components** folder
* Copy **kb/example_code.scs, kb/format.scs** files into **ostis/ims.ostis.kb** folder
* Copy **Gruntfile.js** and replace existing file into **ostis/sc-web** folder
* Copy **components.html** and replace existing file into **ostis/sc-web/client/templates** folder

## Build updated javascript files:

``
cd ostis/sc-web
``<br>
``
grunt build
``<br>

## Build knowledge base:

``
cd ostis/scripts
``<br>
``
./build_kb.sh
``<br>

## Start ostis-system with integrated component:

``
cd ostis/scripts
``<br>
``
./run_sctp.sh
``<br>
In new terminal tab in ostis/scripts folder (Ctrl+Shift+T):<br>
``
./run_scweb.sh
``<br>

Open localhost:8000 in browser and choose **example_code** in external languages tab:

![New component tab](https://i.imgur.com/YpmTvdI.jpg)

New sample component view:

![New component view](https://i.imgur.com/aDJmSKN.jpg)