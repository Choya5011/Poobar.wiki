# Contents
1. [Useful to know](#useful-to-know)  
2. [Script Descriptions](#script-descriptions)  
3. [Theme Structure](#theme-structure)  
4. [Basic JSplitter Guide](#basic-jsplitter-guide)

# Useful to know
**DISCLAIMER: this section contains component recommendations that can help expand the theme outside its stock capabilities & visuals. These are merely suggestions nor should you expect extensive support from me on implementing these.**  

### Updating 
If there has been an update you can choose for either a full re-install or just replacing the updated files.  
Just replacing the ```poobar-scripts``` folder if only the scripts have been modified for example.  
Note that a full re-install will reset any settings you may have modified in your personal install since the CUI config will get replaced.

### Components & Packages
* Components and packages are included in the profile and updated periodically (not continuously). Minor delays between updates may occur.  
* If any included components/packages already exist in Foobar2000, their version may be replaced for this reason (be it an update or rollback).
* The Not-A-Waveform-Seekbar-SMP package checks for updates automatically and will prompt the user when one is available.

### Customizing
* After setup the Fluent Control Panel is also usually set to the Not-A-Waveform-Seekbar-SMP waveform seekbar. If this is not desired:  
- To delete: Preferences -> Columns UI -> Layout -> Bottommost JSplitter -> Right-Click -> Remove Panel  
- To replace: Delete (previous instruct) -> JSplitter it was nested in -> Insert panel -> Panels -> Waveform minibar (mod)  
If deleted the Fluent Control Panel will show an error, simply switch the seekbar mode from waveform to normal.

* [Right-click](#basic-jsplitter-guide) panels to see the context menu options for that panel. If panel has searchbar or scrollbar preferably right click there to get correct menu.
* Component recommendations for customizing the title bar: [UI-Wizard](https://github.com/The-Wizardium/UI-Wizard/) | [foo_openhacks](https://github.com/ttsping/foo_openhacks) | UI Hacks (32-bit)

### Stats tracking
* Playcount toggle in PL view: ```foo_playcount``` or ```lastfm_playcount```. Both components store their own local DB.
* personal rec: The ```foo_lastfm_playcount_sync``` component includes the option of syncing likes to last.fm.
* personal rec: [foo_scrobble](https://www.foobar2000.org/components/view/foo_scrobble) is a component that syncs playcount/scrobbles to last.fm.

### Lyric Components
* The font used for Lyrics in this theme is "UD Digi Kyokasho NP-B, 24pt". To change font if not imported properly:
  * OpenLyrics: Preferences -> Tools -> OpenLyrics -> Display -> check Custom font -> select font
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

# Script Descriptions
**Using Scripts Individually**  
To use a script individually from the theme simply place the poobar-scripts folder in the root directory.  
Then place a JSplitter or SMP in your layout, configure its in-memory script to import one of the ```complete``` scripts included with the theme.  
Example: ```include(fb.ProfilePath + 'poobar-scripts\\poobar\\complete\\Fluent Control Panel.js');```

**Colors & Background**  
Most visual scripts support system, dynamic & custom colors. Dynamic album art background & custom image background.  
See [complete](https://github.com/Choya5011/Poobar/tree/main/profile/poobar-scripts/poobar/complete) directory for scripts.  

**JSplitter/SMP compatibility**  
The following scripts strictly require JSplitter & can not be used with Spider Monkey Panel:
* Main Panel
* Fluent Control Panel
* Any tab scripts

Since they utilize its splitter functionality

## Fluent Control Panel  
**Credit**  
Modified from the original Fluent Control Panel by eurekagliese.  
Original Reddit page: [eureka theme](https://www.reddit.com/r/foobar2000/comments/1mhdyy5/comment/n6ve749/)  

**Description**  
A control panel that uses the Segoe Fluent Icons font for its icons & the panel that inspired this theme.  
Adjusts item placement based on panel size.  

**Customization**  
Properties are accessible by right clicking the control panel area & selecting ```Panel Properties```. See wiki [JSplitter guide](https://github.com/Choya5011/Poobar/wiki/Poobar#basic-jsplitter-guide) for images.  
Refer to [Not-A-Waveform-Seekbar-SMP](https://github.com/regorxxx/Not-A-Waveform-Seekbar-SMP) repo for available waveform presets. These are accessible by right-clicking the waveform area.  
Clicking the album art will perform a media library search on the artist. The rest is self-explanatory.

## Poobar Main Panel
All panels are placed inside one main JSplitter with the MP script as panel placement script.

Relies on (custom) panel captions to place panels. These are accessible inside the CUI layout editor.  
Example:  
```
let fluentControlPanel; try { fluentControlPanel = window.GetPanel('Fluent Control Panel'); } catch (e) { fluentControlPanel = null; }
```  
The ```window``` ```GetPanel(caption)``` is used in this case which relies on the panels' caption.  
```GetPanelByIndex(index)``` is also an option, but is a bit more inflexible depending on the use case. This one is used for the tab script.


If the caption of any of the panels are changed & the MP script isn't adjusted for it the MP can not fetch the panel.

**Customization:**
* For basic layout adjustment such as adjusting control panel height the main panels properties need to be accessed:
    * Preferences -> Display -> Columns UI -> Layout -> select [topmost JSplitter](#theme-structure) -> Configure panel... -> Properties
    * This provides 4 basic adjustments, deeper layout adjustment requires editing the script.
* For deeper customization or making custom themes responsive the script contains the updateLayout function, see its instruction comment inside the script for further info on customizing this.

## poobar tabs
A tab script that scales with tab panel size & adjusts tabs to take all horizontal/vertical space depending on chosen orientation.

## poobar tabs pt
A slightly modified version of 'poobar tabs' meant for the ESLyric presets.  
Behaves slightly different in terms of some visuals & uses pseudo transparency.  
Use 'poobar tabs' for custom themes unless this ones features are desired.

# Theme Structure
## Swapping Layouts
To swap to one of the other layouts simply enter the CUI layout editor and select a layout:  
<img width="740" height="546" alt="Preferences_Layout_154" src="https://github.com/user-attachments/assets/c3457b08-ccbb-40a1-ba21-5c3f76723df5" />  
Note that the ```Amethyst``` layout is a WIP and not fully functional or finished.  
Automation for this via ```fb.RunMainMenuCommand('View/Layout/[layout_name]');``` has not been added yet

## Structure
- Base is a Vertical splitter cause setting the base as a JSplitter makes the JSplitter buggy by having inaccessible panel configuration.
- Tab Stack contains some pre-configured items. These can be swapped out or removed to taste.
- Smooth Browser is used as space filler for certain window sizes.
- The waveform inside Fluent Control Panel can be swapped out for any waveform panel of choice. As long as it is always the only (or topmost) item inside Fluent Control Panel it will be placed accordingly.

**Split layout structure**  
<img width="740" height="546" alt="Layout" src="https://github.com/user-attachments/assets/b2bb14b6-2570-478a-8dbd-a75bf54029c6" />  

**Multi layout structure**  
<img width="740" height="546" alt="multi" src="https://github.com/user-attachments/assets/b36cb014-13bb-4dd5-8540-a5c7f0b459c4" />  

**Multi structure example**  
As can be seen in the CUI layout editors above, the ```multi``` layout has 4 child panels within the main panel.  
These being:
* Tab Stack
* Playlist View
* Lyrics
* Control Panel

The image below is a simple showcase of how the ```multi``` layouts main panel rearranges these children depending on the window state. The ```split``` layout functions similarly, but with other children and one extra child.  
<img width="793" height="329" alt="Illustration2" src="https://github.com/user-attachments/assets/224e4b9d-028c-44a3-8a61-e492c561f5b7" />  

## Design choices
**CUI vs DUI**  
In theory it should be possible to run the theme in DUI, likely with a few script adjustments in both the main panel script and the tab script.  
But the choice was made to use CUI due to ease of use if edits are to be made.

# Basic JSplitter Guide
To configure a JSplitter panel right click it and select 'Panel Properties' or 'Configure panel...'  
'Configure panel...' can also be accessed inside the [CUI Layout](#theme-structure) editor, click the desired JSplitter inside the editor and select 'Configure panel...'

<img width="1010" height="538" alt="context_menu_3" src="https://github.com/user-attachments/assets/77afb56c-060a-43cf-9213-1bdd3e7b7ac0" />

Either of these will open the JSplitter configuration:
<img width="682" height="268" alt="jsplitter_configuration" src="https://github.com/user-attachments/assets/e72c016a-8098-4d4b-93ff-f2b42e9badc0" />

What can be done with this window:
- Scripts can be set: a complete sample, custom file or stored in-memory.
- Packages can be set or update. To update or install a new package select the 'import' option inside the Package manager and select the downloaded package zip file.
- A scripts Properties (settings) can be edited in the Properties tab, a lot of these settings are usually already accessible from the context menu when right-clicking a JSplitter panel. This depends on the script however, usually there are some hidden settings here.