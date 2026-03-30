# Background
### Regular
**Settings**  
* Main panel: Unify = false
* Child panels: Transparency = false
* JSplitter config Appearance tab: use pseudo-transparency = false

### Unified
**Settings**
* Main panel: Unify = true
* Child panels: Transparency = true
* JSplitter config Appearance tab: use pseudo-transparency = true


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

**Description**  
A control panel that uses the Segoe Fluent Icons font for its icons & the panel that inspired this theme.  
Adjusts item placement based on panel size.  

**Customization**  
Properties are accessible by right clicking the control panel area & selecting ```Panel Properties```. See wiki [JSplitter guide](https://github.com/Choya5011/Poobar/wiki/Basic-JSplitter-guide) for images.  
Refer to [Not-A-Waveform-Seekbar-SMP](https://github.com/regorxxx/Not-A-Waveform-Seekbar-SMP) repo for available waveform presets. These are accessible by right-clicking the waveform area.  
Clicking the album art will perform a media library search on the artist. The rest is self-explanatory.

**Nested panels**  
It is possible to plug in a waveform panel and a spectrum analyzer.  
Note that the waveform must always be the topmost panel inside the control panel, for the spectrum analyzer this doesn't really matter.  
<img width="740" height="546" alt="Preferences_Layout_178" src="https://github.com/user-attachments/assets/1677cdf9-bb42-4e48-bca5-e3d6e639f4f5" />


## Poobar Main Panel
**Description**  
All panels are placed inside one main JSplitter with the MP script as panel placement script.

Relies on (custom) panel captions to place panels. These are accessible inside the CUI layout editor.  
Example:  
```
let fluentControlPanel; try { fluentControlPanel = window.GetPanel('Fluent Control Panel'); } catch (e) { fluentControlPanel = null; }
```  
The ```window``` ```GetPanel(caption)``` is used in this case which relies on the panels' caption.  
```GetPanelByIndex(index)``` is also an option, but is a bit more inflexible depending on the use case. This one is used for the tab script.


If the caption of any of the panels are changed & the MP script isn't adjusted for it the MP can not fetch the panel.

**Example Usage**  
This is small example, to see a full setup see ```poo_mp_split.js```, ```poo_mp_multi.js``` in the [complete](https://github.com/Choya5011/Poobar/tree/main/profile/poobar-scripts/poobar/complete) directory, or ```amethyst_mp.js```
See the ```example``` layout to see this example panel placement script in action.
```
// include layout.js
include(fb.ProfilePath + 'poobar-scripts\\poobar\\helpers\\poo_layout.js');

let ww, wh = 0; // see on_size
const controlpanelHeight = 140;
/**
 * Assuming control panel and playlist view are the panel captions
 * these will be turned into layout.p.p1 and p2 later on
*/
const panelNames = ['control panel', 'playlistview'];
let layout = new _layout(panelNames, 150, false); // 150 is default debounce delay, unify is a boolean

// configure blocks: horizontal, halfscreen, normalvertical, narrowvertical, miniplayer, miniplayer_2

layout.horizontal({
    func: () => {
        if (layout.p.p1) { layout.p.p1.Move(0, wh - controlpanelHeight, ww, controlpanelHeight); layout.p.p1.ShowCaption = false; layout.p.p1.Locked = true; layout.p.p1.Hidden = false; }
        if (layout.p.p2) { layout.p.p2.Move(0, 0, ww, wh - controlpanelHeight); layout.p.p2.ShowCaption = false; layout.p.p2.Locked = true; layout.p.p2.Hidden = false; }
    },
    debouncefunc: () => {
        /**
         * this example does not use debouncefunc, but this block is dedicated to panel placement that requires a delay, func is instant.
         * anything inside this gets hidden and frozen during a resize. It is useful for items that are heavier to resize, for example a tabstack with a lot of items.
         * this prevents resizing stutter during manual resizing, stutter concerns do not matter when using snap layouts.
         * But if there were a third heavy panel it would go: if (layout.p.p3) { your code (Adjust PanelObject Members/Methods such as .Move (see JSplitter PanelObject docs)) }
        */
    },
    delay: 200 // custom debouncefunc delay for **this block**, ignores the earlier set default of 150. Does not affect other blocks like the halfscreen block.
});

layout.miniplayer_2({
    func: () => {
        if (layout.p.p1) { layout.p.p1.Move(0, 0, ww, wh); layout.p.p1.ShowCaption = false; layout.p.p1.Locked = true; layout.p.p1.Hidden = false; } // control panel fullscreen
        if (layout.p.p2) layout.p.p2.Hidden = true; // hide playlistview
    }
});

function on_size(width, height) {
	ww = window.Width;
    wh = window.Height;
    if (!ww || !wh) return;
	
    layout.update(); // call update in on_size
}
```
This example only addresses 2 of the 6 window states.

**Customization:**
* For basic layout adjustment such as adjusting control panel height the main panels properties need to be accessed:
    * Preferences -> Display -> Columns UI -> Layout -> select [topmost JSplitter](#theme-structure) -> Configure panel... -> Properties
    * This provides 4 basic adjustments, deeper layout adjustment requires editing the script.
* For deeper customization or making custom themes "responsive" the script contains the updateLayout function, see its instruction comment inside the script for further info on customizing this.

## poobar tabs
A tab script that scales with tab panel size & adjusts tabs to take all horizontal/vertical space depending on chosen orientation.

## poobar tabs pt
A slightly modified version of 'poobar tabs' meant for the ESLyric presets.  
Behaves slightly different in terms of some visuals & uses pseudo transparency.  
Use 'poobar tabs' for custom themes unless this ones features are desired.

# Theme Structure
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