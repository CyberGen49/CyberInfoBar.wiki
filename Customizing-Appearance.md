This page will detail the creation of themes and customization options available in CyberInfoBar.

## Disclaimer

Before reading any further, make sure you understand the [Variable Basics](https://github.com/CyberGen49/CyberInfoBar/wiki/Variable-Basics). Without this knowledge, you'll be pretty confused.

## Themes

If you don't want to dive into setting your own customization options, you can select from a list of ready-made themes. To view and activate themes:

1. Click **Settings** in the bar
2. In the Settings menu, click **Themes**
3. Once you're in the Themes menu, you can select any of the themes from the list, or you can open themes folder

## Creating Your Own Theme

To create your own theme, open **Settings > Themes**, then click **Open folder...**

Make a copy of **Default.ini** (or another theme you'd like to build off of), and add variables as detailed by [the Variable Basics page](https://github.com/CyberGen49/CyberInfoBar/wiki/Variable-Basics).

Once your new theme file is created, open the Themes menu once again and click **Refresh menu contents**

# Appearance Options

### Notes

* You can get colour codes by using [Google's Colour Picker](https://www.google.com/search?q=color+picker) and copying the **HEX** value (without the `#` character). Note that this colour picker doesn't include opacity. 
    * For options that support transparency, pick your colour with the same tool, then use [this GitHub page](https://www.google.com/search?q=color+picker) to find the 2-character opacity code and place it at the end of your hex code.
* Font Weight is the thickness of the characters of a font. Think of it like some fonts' built in settings for "Light", "Regular", "Medium", "Bold", etc. Font weights should typically be set somewhere between 100 and 1000.
* Some settings are set to "The value of" another variable, by default. This means that they will use the same value of the variable they reference, even if that variable changes. This doesn't stop you from changing the variable though, as it can be overridden like any other.
* The Acrylic settings also include the drop shadow seen in the bar and popout menus, so by disabling Acrylic, you'll lose the drop shadow.

### Jump to an Option

#### Colours and Opacity

* [Bar Background Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-background-colour---barbackgroundc)
* [Bar Decoration Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-decoration-colour---bardecorationc)
* [Bar Text Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-text-colour---bartextc)
* [Bar Text Hover Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-text-hover-colour---barmenuitemhoverc)
* [Menu Background Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-background-colour---menubackgroundc)
* [Menu Text Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-text-colour---menutextc)
* [Menu Text Hover Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-text-hover-colour---menuitemtexthoverc)
* [Menu Text Disabled Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-text-disabled-colour---menutextdisabledc)
* [Menu Text Disabled Hover Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-text-disabled-hover-colour---menutextdisabledhoverc)
* [Menu Separator Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-separator-colour---menusepc)
* [Menu Item Hover Colour](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-item-hover-colour---menuitemhoverc)
* [Bar Opacity](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-opacity---baropacity)
* [Menu Opacity](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-opacity---menuopacity)

#### Fonts, Sizes, and Weights

* [Bar Font](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-font---barfont)
* [Bar Font Size](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-font-size---barfontsize)
* [Bar Font Weight](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-font-weight---barfontweight)
* [Bar Bolded Text Font](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-bolded-text-font---barfontbold)
* [Bar Bolded Text Font Weight](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-bolded-text-font-weight---barfontweightbold)
* [Menu Item Font](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-item-font---menuitemfont)
* [Menu Item Font Size](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-item-font-size---menuitemfontsize)
* [Menu Item Font Weight](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-item-font-weight---menuitemfontweight)
* [Menu Keyboard Shortcut Font](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-keyboard-shortcut-font---menushortcutfont)
* [Menu Keyboard Shortcut Font Weight](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-keyboard-shortcut-font-weight---menushortcutfontweight)

#### Spacing and Sizing

* [Menu Vertical Offset](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-vertical-offset---menuverticaloffset)
* [Menu Horizontal Offset](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-horizontal-offset---menuhorizontaloffset)
* [Menu Corner Radius](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-corner-radius---menucornerradius)
* [Menu Separator Padding](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-separator-padding---menuseppadding)
* [Menu Item Padding](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-item-padding---menuitempadding)
* [Menu Icon Size](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-icon-size---menuiconsize)
* [Menu Icon Horizontal Offset](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-icon-horizontal-offset---menuiconoffsetx)
* [Menu Icon Vertical Offset](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-icon-vertical-offset---menuiconoffsety)

#### Toggles and Miscellaneous

* [Menu Shortcut Hints](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-shortcut-hints---menushortcuthints)
* [Bar Acrylic](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-acrylic---baracrylic)
* [Menu Acrylic](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-acrylic---menuacrylic)
* [Bar Acrylic Type](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#bar-acrylic-type---baracrylictype)
* [Menu Acrylic Type](https://github.com/CyberGen49/CyberInfoBar/wiki/Customizing-Appearance#menu-acrylic-type---menuacrylictype)



## Colours and Opacity

### Bar Background Colour - `barBackgroundC`

The background colour of the bar (don't include opacity)

* **Default:** `ffffff`

### Bar Decoration Colour - `barDecorationC`

The colour of the decorative single pixel line at the bottom of the bar

* **Default:** `aaaaaa`

### Bar Text Colour - `barTextC`

The bar text colour

* **Default:** `000000dd`

### Bar Text Hover Colour - `barMenuItemHoverC`

The colour of bar button text when hovered over

* **Default:** `0000002a`

### Menu Background Colour - `menuBackgroundC`

The background colour of popout menus (don't include opacity)

* **Default:** The value of `barBackgroundC`

### Menu Text Colour - `menuTextC`

The text colour of popout menu items

* **Default:** The value of `barTextC`

### Menu Text Hover Colour - `menuItemTextHoverC`

The colour of a popout menu item's text when hovered over

* **Default:** The value of `barTextHoverC`

### Menu Text Disabled Colour - `menuTextDisabledC`

The popout menu text colour for disabled items, submenu indicators, and keyboard shortcut hints

* **Default:** `666666dd`

### Menu Text Disabled Hover Colour - `menuTextDisabledHoverC`

The popout menu text colour for disabled items, submenu indicators, and keyboard shortcut hints when hovered over

* **Default:** The value of `menuTextDisabledC`

### Menu Separator Colour - `menuSepC`

The colour of popout menu item separators

* **Default:** `00000022`

### Menu Item Hover Colour - `menuItemHoverC`

The colour of a menu item's background when hovered over

* **Default:** The value of `barMenuItemHoverC`

### Bar Opacity - `barOpacity`

The opacity of the bar background, with 0 being completely transparent and 100 being completely opaque.

* **Default:** `70`

### Menu Opacity - `menuOpacity`

The opacity of menu backgrounds, with 0 being completely transparent and 100 being completely opaque.

* **Default:** `70`



## Fonts, Sizes, and Weights

### Bar Font - `barFont`

The font of bar text

* **Default:** `Helvetica Neue Regular`

### Bar Font Size - `barFontSize`

The font size of bar text

* **Default:** `10`

### Bar Font Weight - `barFontWeight`

The font weight of bar text

* **Default:** `500`

### Bar Bolded Text Font - `barFontBold`

The font of bolded bar text

* **Default:** `Helvetica Neue Regular`

### Bar Bolded Text Font Weight - `barFontWeightBold`

The font weight of bolded bar text

* **Default:** `700`

### Menu Item Font - `menuItemFont`

The font of menu item text

* **Default:** The value of `barFont`

### Menu Item Font Size - `menuItemFontSize`

The font size of menu item text

* **Default:** The value of `barFontSize`

### Menu Item Font Weight - `menuItemFontWeight`

The font weight of menu item text

* **Default:** The value of `barFontWeight`

### Menu Keyboard Shortcut Font - `menuShortcutFont`

The font of keyboard shortcut hints

* **Default:** The value of `menuItemFont`

### Menu Keyboard Shortcut Font Weight - `menuShortcutFontWeight`

The font weight of keyboard shortcut hints

* **Default:** `500`



## Spacing and Sizing

### Menu Vertical Offset - `menuVerticalOffset`

The number of pixels to vertically separate popout menus from the main bar

* **Default:** `10`

### Menu Horizontal Offset - `menuHorizontalOffset`

The number of pixels to move menus horizontally from the start of their source button. Positive values move the menu right, vice versa for negative

* **Default:** `5`

### Menu Corner Radius - `menuCornerRadius`

The radius of menu rounded corners. Note that the acrylic background doesn't care about rounded corners, so it'll peak out behind them. Set this to 0 for square corners

* **Default:** `6`

### Menu Separator Padding - `menuSepPadding`

The number of pixels between separated menu items. The separator will be placed in the middle of this distance

* **Default:** `11`

### Menu Item Padding - `menuItemPadding`

The padding, in pixels, to apply above and below each menu item's text. Smaller values mean thinner menu buttons

* **Default:** `6`

### Menu Icon Size - `menuIconSize`

The size, in pixels, of menu item icons (square)

* **Default:** `22`

### Menu Icon Horizontal Offset - `menuIconOffsetX`

The number of pixels menu item icons will be offset from the top left corner of the menu item, horizontally

* **Default:** `10`

### Menu Icon Vertical Offset - `menuIconOffsetY`

The number of pixels menu item icons will be offset from the top left corner of the menu item, vertically

* **Default:** `4`



## Toggles and Miscellaneous

### Menu Shortcut Hints - `menuShortcutHints`

Should keyboard shortcut hints be shown in menus such as the System menu?

* **Default:** `true`

### Bar Acrylic - `barAcrylic`

Should Windows 10 Acrylic blur be applied to the background of the bar? Set this option to false if you're experiencing poor performance.

* **Default:** `true`

### Menu Acrylic - `menuAcrylic`

Should Windows 10 Acrylic blur be applied to the background of popup menus? Set this option to false if you're experiencing poor performance.

* **Default:** The value of `barAcrylic`

### Bar Acrylic Type - `barAcrylicType`

The acrylic blur type to use behind the bar. `barAcrylic` must be set to true for this to do anything.

* **Default:** `Acrylic`
* **Acceptable:** `Acrylic`, `Blur`

### Menu Acrylic Type - `menuAcrylicType`

The acrylic blur type to use behind popout menus. `menuAcrylic` must be set to true for this to do anything.

* **Default:** `Acrylic`
* **Acceptable:** `Acrylic`, `Blur`