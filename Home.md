# **Welcome to the wiki-editor-3.0 wiki!**

Installation option is now available with ./install.sh script.

Options are:
`sudo ./install.sh --install`
`sudo ./install.sh --uninstall`

New release with **GTK+4** and **Webkit** Integration

You can set options within **araclar.py** as you wish.
* key for shortcut
* format for window
* if no shortcut wanted simply define it as None
* whatever given before = defined as label and
* for each format {} reperesents entry..
* to append '{' or '}' < these characthers
* add 2 for each one to be presented in text.
* **Example:**
* `"A template creator for Infobox software.": {`
     `"<primary>0": \`
     `"{{{{Infobox software|\`
 `name={}|screenshot={}|caption={}\`
 `|developer={}|genre={}|license={}|\`
 `operating system={}|website={}\`
 `}}}}"`
     `},`
![Screenshot from 2024-06-18 22-21-11](https://github.com/anilcorekci/wiki-editor-3.0/assets/35172975/4e854d9b-05be-41f8-b193-9dc239d406a5)

* Description # in a list > text before > text after < shortcut key
* if you don't want to define shortcut keep the list size 2
* `"A set of tag for bold text":["'''" ,"'''", "<primary>B"],`

***

![Screenshot from 2024-06-18 22-23-05](https://github.com/anilcorekci/wiki-editor-3.0/assets/35172975/ad5cf5d6-c6f4-4711-b8cf-cdeb43f76d2b)

* Toolbar shortcuts will be automatically append to shortcut window.
* These can be also listed in the command line with:
* `Wiki-Editor -s`
![Screenshot from 2024-06-18 22-26-54](https://github.com/anilcorekci/wiki-editor-3.0/assets/35172975/fe487fe6-de54-4f5d-b33f-f4e5617298f1)

With super+E you can initialize a preview **with python Webkit 6.0 **
***
![Screenshot from 2024-06-18 22-30-40](https://github.com/anilcorekci/wiki-editor-3.0/assets/35172975/789d8a9d-9f63-491d-b34f-4e2039d76fc1)
