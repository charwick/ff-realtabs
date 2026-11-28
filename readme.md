# Real Tabs Userchrome for Firefox

This is a pair of CSS files to correct several modish shortcomings of Firefox's Nova (v157-current) interface that did not previously exist in the Australis (v29-56) and Photon (v57-88) interfaces. It features:

* Contrast between functional areas – viz. active and inactive tabs, and the preferences sidebar – a nice feature of the Photon era that's been squeezed out by Light/Dark modes
* Crisp 1px borders and inset shadow for contrast on text boxes
* Subtle embossing of text and icons for added contrast
* Connection of functional elements – viz. the tab to the titlebar, as opposed to Proton's disconnected floating tabs
* Gentle gradients and highlights

If you find bugs or want to suggest improvements, feel free to open an issue or submit a pull request.

Revision 13 supports the new Nova userchrome (v157+) and no longer requires the Firefox Colors extension. Smart windows are not yet supported, and the preferences page has yet to be updated.

### [See what it looks like](https://twitter.com/C_Harwick/status/1740066979963400220).

## How to install

_See also [more detailed instructions](https://www.userchrome.org/how-create-userchrome-css.html)._

1. Navigate to about:config
2. Search for the `toolkit.legacyUserProfileCustomizations.stylesheets` preference and set it to `true`
3. Create a folder called `Chrome` in your Firefox user profile folder and add these two CSS files
4. Restart Firefox

I also recommend setting the `widget.non-native-theme.enabled` preference to `false` to disable Firefox's custom widgets and use the native system widgets.