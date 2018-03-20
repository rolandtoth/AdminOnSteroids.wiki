*Autoload CKEditor plugins and skins*

**Plugins**

You can select from these plugins to add to CKEditor enabled fields:

- [Auto Grow](http://ckeditor.com/addon/autogrow)
- [Auto Link](http://ckeditor.com/addon/autolink)
- [Auto Save](http://ckeditor.com/addon/autosave)
- [CodeMirror](http://ckeditor.com/addon/codemirror) (available when viewing editor Source)
- [Code Snippet](http://ckeditor.com/addon/codesnippet) (adds a toolbar button)
- [Div](http://ckeditor.com/addon/div) (adds a toolbar button)
- [Find](http://ckeditor.com/addon/find) (adds toolbar buttons)
- [Indent](https://ckeditor.com/cke4/addon/indent) (adds toolbar buttons)
- [Justify](http://ckeditor.com/addon/justify) (adds text-align toolbar buttons)
- [Keep TextSelection](http://ckeditor.com/addon/textselection)
- [Keystrokes](https://processwire.com/talk/topic/12768-anyone-successfully-added-ckeditor-shortcut-keys/?do=findComment&comment=116190)
- [Link Files](https://github.com/Toutouwai/CkeLinkFiles) (adds a toolbar button)
- [Link Hover](https://github.com/Toutouwai/linkhover)
- [Magic Line](http://ckeditor.com/addon/magicline)
- [Mathjax](https://ckeditor.com/cke4/addon/mathjax) (adds a toolbar button)
- [Maximize](http://ckeditor.com/addon/maximize) (unavailable in inline mode)
- [Media (oEmbed)](http://ckeditor.com/addon/oembed) (adds a toolbar button)
- [Open Link](https://ckeditor.com/cke4/addon/openlink)
- [Show Blocks](http://ckeditor.com/addon/showblocks) (adds a toolbar button)
- [Smaller Selection](https://ckeditor.com/cke4/addon/smallerselection)
- [Templates](https://ckeditor.com/cke4/addon/templates) (adds a toolbar button)
- [Token](https://github.com/rael9/token-replacement-ckeditor-plugin) (adds a toolbar button)
- [WordCount](https://ckeditor.com/cke4/addon/wordcount)

If a plugin adds toolbar items then they will be added to the beginning of the toolbar.
The asmField order determines the order of the toolbar buttons.

The oEmbed plugin requires the "HTML purifier" to be turned off for the CKEditor field to work, otherwise iframes will be removed on saving the page.

The Keep TextSelection plugin currently doesn't work with the dialog source mode but only with the "default" source mode. You'll have to add the "Source" command to your field's toolbar configuration manually, or you can use ctrl+u if you have enabled the Keystrokes plugin from the list.

*CKEaddons configuration section:*

![CKEaddons](https://rolandtoth.hu/pic/aos/aos-ckeaddons.png "CKEaddons")

**Skin**

Here you can choose from the default and [LightWire](http://modules.processwire.com/modules/editor-skin-lightwire/) skins. The LightWire skin is made by **nico**.

Note that the setting "Enabled fields" has no effect on the skin.

*CKEditor field toolbar with extra plugins and LightWire skin:*

![CKEaddons-editor](https://rolandtoth.hu/pic/aos/aos-ckeaddons-editor.png "CKEaddons-editor")

**Enabled fields**

By default all CKEditor fields will load the plugins you enable.
Here you can restrict the submodule to selected fields only.

**Custom config and style**

You can set custom path to CSS and JavaScript files in the "Asset paths" section in the module (at bottom of the page).
Paths should be relative to the site root, eg.

`
site/templates/scripts/cke.js
`

You can use the "CKE/sample-cke.js" file from the module's directory to start with.
Options entered to the field's "Custom Config Options" will be preserved (and they have priority).

Similarly you can enter a custom path to a CSS file and that will be used if the file exists, and if there's nothing set in the field's "Custom Editor CSS File" setting (Input tab).