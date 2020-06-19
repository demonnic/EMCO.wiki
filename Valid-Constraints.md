# Constraints and their defaults
Below is a lua table which shows all the valid settings for constraints, as well as what the defaults are for that constraint. These are in addition to the usual x,y,height,width etc available to Geyser.Container objects.
```lua
{
  timestamp = false,                   -- display timestamps on the miniconsoles?

  blankLine = false,                   -- put a blank line between appends/echos?

  scrollbars = false,                   -- enable scrollbars for the miniconsoles?

  customTimestampColor = false,        -- if showing timestamps, use a custom color?

  mapTab = false,                      -- should we attach the Mudlet Map to this EMCO?

  mapTabName = "",                     -- which tab we should attach the map to? Has no default, if you try to 
                                       -- set mapTab = true and do no provide mapTabName it will throw an error

  blinkFromAll = false,                -- should tabs still blink, even if you're on the 'all' tab?

  preserveBackground = false,          -- preserve the console background during append()?

  gag = false,                         -- when running :append(), should we also gag the line?

  timestampFormat = "HH:mm:ss",        -- Format string for the timestamp. Uses getTime()

  timestampBGColor = "blue",           -- Custom BG color to use for timestamps. Any valid Geyser.Color works.

  timestampFGColor = "red",            -- Custom FG color to use for timestamps. Any valid Geyser.Color works.

  allTab = false,                      -- Should we send everything to an 'all' tab?

  allTabName = "All",                  -- And which tab should we use for the 'all' tab?

  blink = false,                       -- Should we blink tabs that have been written to since you looked at them?

  blinkTime = 3,                       -- How long to wait between blinks?

  fontSize = 9,                        -- What fontSize to use for the miniconsoles?

  font = "Ubuntu Mono",                -- What font to use for the miniconsoles?

  tabFont = "Bitstream Vera Sans",     -- What font to use for the tab text?

  activeTabCSS = "",                   -- What CSS to use for the active tab? set to "" to use Color settings instead

  inactiveTabCSS = "",                 -- What CSS to use for the inactive tab? set to "" to use Color settings instead

  activeTabFGColor = "purple",         -- What color to use for the text on the active tab. Any Geyser Color works

  inactiveTabFGColor = "white",        -- What color to use for the text on the inactive tab. 
                                       -- Any Geyser Color works

  activeTabBGColor = "<0,180,0>",      -- What BG color to use for the active tab? activeTabCSS overrides this.
                                       -- Any Geyser Color works

  inactiveTabBGColor = "<60,60,60>",   -- What BG color to use for the inactive tab? inactiveTabCSS overrides this
                                       -- Any Geyser Color works

  consoleColor = "black",              -- Default background color for the miniconsoles.
                                       -- Any Geyser Color works

  tabBoxCSS = "",                      -- CSS for the tabBox *in its entirety* 

  tabBoxColor = "black",               -- What color to use for the tabBox? overridden by tabBoxCSS
                                       -- Any Geyser Color works

  consoleContainerCSS = "",            -- CSS to use for the container holding the miniconsoles

  consoleContainerColor = "black",     -- Color to use for the container holding the miniconsole
                                       -- Any Geyser Color works

  gap = 1,                             -- How many pixels to put between the tabs and the miniconsoles

  consoles = { "All" },                -- List of tabs for the EMCO

  allTabExclusions = {},               -- List of tabs which you don't want to have included in the allTab. 

  tabHeight = 25,                      -- How many pixels high should the tabs be?

  autoWrap = true,                     -- Use autowrap for the miniconsoles?

  wrapAt = 300,                        -- Number of characters to wrap at, if autoWrap is turned off.

  topMargin = 0,                       -- additional margin between the top of the miniconsoles and the top of the container they sit in.

  leftMargin = 0,                      -- additional margin on the left side of the miniconsoles.

  bottomMargin = 0,                    -- additional margin on the bottom of the miniconsoles.

  rightMargin = 0,                     -- additional margin on the right side of the miniconsoles.
}
```
