**DISCLAIMER: this section contains component recommendations that can help expand the theme outside its stock capabilities & visuals. These are merely suggestions nor should you expect extensive support from me on implementing these.**  

### Updating  
Download the new version and install as usual, if the version notes any directory changes it is recommended to delete the old ```poobar-scripts``` folder. This prevents unused files.  
Note that a full re-install will reset any settings you may have modified in your personal install since the CUI config will get replaced.  
A full re-install is generally recommended as changed script properties could leave unused duplicate properties behind, an updated CUI config prevents that.

### Components & Packages
* Components and packages are included in the profile and updated periodically (not continuously). Minor delays between updates may occur.  
* If any included components/packages already exist in Foobar2000, their version may be replaced for this reason (be it an update or rollback).
* The Not-A-Waveform-Seekbar-SMP package checks for updates automatically and will prompt the user when one is available.

### Customizing
**Fluent Control Panel**  
After setup the Fluent Control Panel is also usually set to the Not-A-Waveform-Seekbar-SMP waveform seekbar. If this is not desired:  
- To delete: Preferences -> Columns UI -> Layout -> Bottommost JSplitter -> Right-Click -> Remove Panel  
- To replace: Delete (previous instruct) -> JSplitter it was nested in -> Insert panel -> Panels -> Waveform minibar (mod)  

If deleted the Fluent Control Panel will show an error, simply switch the seekbar mode from waveform to normal.  
It is recommended to delete it if there are no plans to use it.

**General**  
* [Right-click](#basic-jsplitter-guide) panels to see the context menu options for that panel. If panel has searchbar or scrollbar preferably right click there to get correct menu.
* Component recommendations for customizing the title bar: [UI-Wizard](https://github.com/The-Wizardium/UI-Wizard/) | [foo_openhacks](https://github.com/ttsping/foo_openhacks) | UI Hacks (32-bit)

### Stats tracking
* Playcount toggle in PL view uses ```foo_playcount```.
* Not included: [foo_scrobble](https://www.foobar2000.org/components/view/foo_scrobble) component that syncs playcount/scrobbles to last.fm.
* Legacy: ```foo_lastfm_playcount_sync``` component includes the option of syncing likes to last.fm. No longer available from official source, Fluent Control Panel supports it for users that have access to the component.


### Lyrics
* The font used for Lyrics in this theme is "UD Digi Kyokasho NP-B, 24pt". To change font if not imported properly:
  * ESLyric: Richt Click -> Panel Options... -> Font & Color

### Queue button instructions
* left click: add
* right click: remove
* middle click: clear
* select multiple tracks -> double click then right click (reason for combo: bugged/incomplete): adds tracks randomly

### Troubleshooting
1. If there is a pop-up about the rating each time the Fluent Control Panel script is loaded: right click the rating stars & set mode to ```foo_playcount``` or another mode of choice. This will eliminate the popup.
2. If monitor resolution is changed while foobar is open restart to refresh.
3. If ever locked out of access to preferences button: ctrl + p