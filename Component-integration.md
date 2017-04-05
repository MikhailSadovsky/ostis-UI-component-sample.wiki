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
* Copy **example.component** folder into **ostis** folder
* Copy **example_code.scs, format.scs** files into **ostis/kb** folder
* Copy **update_component.sh** script into **ostis/scripts** folder

## Start ostis-system with integrated component:

``
cd ostis/scripts
``<br>
``
chmod +x update_components.sh
``<br>
``
./update_components.sh
``<br>
``
./build_kb.sh
``<br>
``
./run_sctp.sh
``<br>
In new terminal tab in ostis/scripts folder (Ctrl+Shift+T):<br>
``
./run_scweb.sh
``<br>

Open localhost:8000 in browser and choose **example_code** in external languages tab:

![OSTIS UI component sample](http://i.imgur.com/gh8mHpp.jpg)
