# XML configuration

## config/config.xml
`<config>`
	`<server></server>`
	`<defaultwebservice></defaultwebservice>`
	`<defaultlanguage>BE_NL</defaultlanguage>`
	`<translationmap>text/</translationmap>`
	`<fxmenuxml>fxmenu.xml</fxmenuxml>`
	`<defaultscreen/>`
	`<UIsettings>`
		`<fontname>Serif</fontname>`
		`<fontsize>10</fontsize>`
		`<panelpadding>4</panelpadding>`
		`<panelarc>2</panelarc>`
		`<imagearc>2</imagearc>`
		`<buttonfontsize>10</buttonfontsize>`
		`<tabfontsize>14</tabfontsize>`
	`</UIsettings>`
	`<UIelements>`
		`<waiticon>icons/wait.png</waiticon>`
		`<expandicon>icons/expand.png</expandicon>`
	`</UIelements>`
`</config>`

**server**
Server url of full path, where the config map is located

**defaultwebservice**
Optional webservice path to use in project

**defaultlanguage**
language loaded on startup
the prefix '.xml' is added to form the complete filename

**translationmap**
submap of config where translations are stored

**fxmenuxml**
menu xml file

**defaultscreen**
optional java full class name

**UIsettings**
Various graphical settings

**UIelements**
named elements used in the user interface
waiticon and expandicon are used in FXProjectBase and refer to icon files
