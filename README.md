# Weather Cal — Open-Meteo Edition

<img src="https://github.com/iceman73/Weather-Cal/blob/main/images/header.jpg" width="350" height="330" alt="Screenshot of a sample Weather Cal widget">

This is a Scriptable widget that lets you display, position, and format multiple elements without writing any Javascript code. There are [many built-in widget items](#widget-items), including events, reminders, weather, battery, and much more. Weather Cal also fully supports [custom items](#custom-elements), and you can even [embed existing widgets](#embed-existing-widgets) into Weather Cal layouts.

This fork of [glitzzzy/Weather-Cal](https://github.com/glitzzzy/Weather-Cal) replaces OpenWeatherMap with [Open-Meteo](https://open-meteo.com/) while retaining the original widget layout, calendar, reminders, and customization features.

## What's new

- No OpenWeatherMap account, API key, or paid weather subscription required for personal, non-commercial use.
- Automatic location detection using Scriptable's native iOS location services and reverse geocoding; no fixed city or coordinates required.
- Current conditions, feels-like temperature, dew point, UV index, precipitation probability, eight-day and hourly forecast data, sunrise and sunset.
- Fahrenheit and Celsius support through the existing widget preferences.
- A single shared forecast request for weather and sunrise/sunset, with automatic forecast time-zone selection.
- Weather cache refreshed after 15 minutes when the widget runs; cached data is invalidated when coordinates change by more than 0.02 degrees on either axis, temperature units change, or the local calendar day changes.
- Same-location cached forecast fallback for up to three hours if a request fails.
- New installations default to a 15-minute location update interval. Existing installations retain their saved preference.
- Open-Meteo weather codes mapped to existing Weather Cal icons. Weather condition descriptions are currently in English.

Weather data is provided by [Open-Meteo](https://open-meteo.com/) under its [applicable terms and attribution requirements](https://open-meteo.com/en/terms). The public API is intended for non-commercial use. Commercial users should review the provider's licensing and access options.

## Table of contents
- [What's new](#whats-new)
- [Setup](#setup)
  - [Upgrade an existing installation](#upgrade-an-existing-installation)
  - [Automatic location and troubleshooting](#automatic-location-and-troubleshooting)
- [Settings](#settings)
- [Layout](#layout)
  - [Widget items](#widget-items)
  - [Spacing and alignment](#spacing-and-alignment)
  - [ASCII](#ascii)
- [Technical details](#technical-details)
- [Custom elements](#custom-elements)
  - [Custom backgrounds](#custom-backgrounds)
  - [Custom items](#custom-items)
  - [Embed existing widgets](#embed-existing-widgets)

## Setup
Setting up Weather Cal is easy:

1. Copy the code in [weather-cal.js](https://raw.githubusercontent.com/iceman73/Weather-Cal/main/weather-cal.js). (You don't need to do anything with weather-cal-code.js.)

2. Paste the code into a new Scriptable script. This is the widget script.

3. Run the script. It will download the backend if it is not already installed and walk you through setup. Allow Scriptable access to your location when prompted. No weather API key is needed. If you already have the original backend installed, follow the upgrade instructions below.

4. Add a Scriptable widget to your iPhone home screen, then edit the widget and select your Weather Cal script.

The following screenshots show the original setup flow; any OpenWeather API key prompts shown are obsolete in this fork.

![Screenshots showing how to set up Weather Cal](https://github.com/iceman73/Weather-Cal/blob/main/images/setup.jpg)

Once Weather Cal is set up, you can make multiple widgets by duplicating the widget script. You only need one copy of the Weather Cal code script.

If you want a transparent or translucent widget, use [the Widget Blur script](https://github.com/glitzzzy/Widget-Blur/). At the end of that script, select "Export to Photos", and then use the photo as your widget background.

### Upgrade an existing installation

Keep your existing widget script name, layout, and customizations. In Scriptable, edit each existing Weather Cal widget script and replace its `gitHubUrl` line with:

```javascript
const gitHubUrl = "https://raw.githubusercontent.com/iceman73/Weather-Cal/main/weather-cal-code.js"
```

Run the script, select **Update code**, confirm **Update**, then close and rerun the script. The backend is shared by widget scripts using the same Scriptable storage location, so updating it once is sufficient for those widgets. Change the URL in every widget script to prevent an older launcher from downloading the upstream backend later.

Under **Edit preferences**, set **Location update frequency** to `15` minutes if you want the new default. Existing saved preferences are not automatically overwritten. No API key is needed, and existing layouts, backgrounds, and preferences should be retained.

### Automatic location and troubleshooting

- Enable location access for Scriptable in iOS Settings > Privacy & Security > Location Services. Enable Precise Location if you want more accurate local forecasts.
- Weather Cal uses the current iPhone coordinates and attempts to reverse-geocode the city name. If location retrieval fails, it uses the last cached location when available.
- The location update frequency is configurable in widget preferences: `0` requests a location on each widget execution, `15` is the new default, and `-1` keeps the cached location once acquired.
- To force a fresh location and forecast, run the widget script and choose **Other settings > Refresh weather and location**, then run it again.
- If weather is blank, check location permissions, internet connectivity, and the update URL. Run a preview to troubleshoot.
- iOS determines when home-screen widgets actually execute. A 15-minute cache or location setting does not guarantee that iOS will refresh the widget every 15 minutes.
- Coordinates are sent to Open-Meteo to retrieve forecasts. Weather and last-known location are cached using Scriptable's configured local or iCloud file manager.

## Settings
Once you've set up Weather Cal, run the widget script again to access the settings menu, where you can:

- Show a preview in the Scriptable app
- Change the background
- Edit your preferences for the widget
- Refresh weather and location (under **Other settings**)
- Update the backend code for Weather Cal
- Reset your widget back to default settings

In the preferences menu, you can change the overall widget settings, customize the font, size, color, and language of text, and adjust settings for each individual widget item.

## Layout
The only aspect of the widget that you can't change in the settings menu is the layout. Luckily, it's easy to do. In the widget script, you'll see a section that looks similar to this:
```
row 
  column
    date
    sunset
    battery 
    space
    events
    
  column(90)
    current
    future
```
The layout is just a list of [widget items](#widget-items) and [layout items](#spacing-and-alignment). Keep reading to find out which items are available and how to position them on the widget.

### Widget items
You can add the following items to your widget:
 
- `battery`
- `covid`
- `date` 
- `events` 
- `greeting`
- `reminders`
- `sunrise`, which shows the sunrise or sunset time automatically
- custom `text`, by writing `text(Your text here)`
- Weather items
	- `current` conditions
	- `future` weather (next hour or next day)
	- `hourly` forecast list
	- `daily` forecast list
- `week` - week number for current Date

If you want to change how an item looks, run the widget script and choose "Edit preferences". Most items allow you to adjust how they display.

### Spacing and alignment
You can change the layout of the widget using the following __layout items__: 

* The `row` and `column` items create the structure of the widget. You can add or remove rows and columns, just remember that you __always__ need at least one row and one column, and every row has to start with a column. If you want to specify the size of a row or column, use parentheses: `row(50)` or `column(100)`.

* You can add an alignment item (`left`, `right`, or `center`) anywhere in the layout, and it will align everything after it. 

* Using `space` will add a space that automatically expands to fill the vertical space, pushing the items above and below it. You can make fixed-sized spaces using parentheses, like this: `space(50)`.

### ASCII
If you want to [draw your widget using ASCII](https://twitter.com/glitzzzy/status/1316614631868166144), delete all of the items and draw your widget like this:
```
 -------------------
 |date    |   90   |
 |battery |current |
 |sunrise |future  |
 |        |        |
 -------------------
 |           events|
 -------------------
```
A full line of `-` (dashes) starts and ends the widget, or makes a new row. Put `|` (pipes) around each column. The spaces around each element name will determine the alignment (left, right, or center). For example, `events` are aligned to the right in the example above. Adding a row with nothing in it will add a flexible space. Starting a column with a number will set it to that width. (The right-hand column in the example above has a width of 90.)

## Technical details
Weather Cal consists of the following components:

- A container script (weather-cal.js) that houses the user's layout, settings, and any  customizations.
- A modular code script (weather-cal-code.js) with the following elements:
  - A layout generator that converts simple, text-based layout descriptions into logical `WidgetStack` structures.
  - A collection of commonly-used widget items, including the date, upcoming events, and weather information.
  - A preferences editor that lets users customize how each item looks and behaves.
  - A set of helper functions for the built-in features that can also be used by custom elements.
  - An Open-Meteo forecast adapter with location- and units-aware caching and weather-code mapping. Weather and sunrise elements reuse the same forecast payload.
  
Additional documentation will be in the wiki, once it is ready.

## Custom elements
You can create custom backgrounds and widget items that are not deleted when you update the Weather Cal code script. You can override any of the built-in widget items, and you can even [embed existing widgets](#embed-existing-widgets).

To begin, copy and paste `const custom = {  }` right after `const code` is declared. Your code should look like this:

```javascript
const code = importModule(codeFilename)
const custom = {  }
```

Then, modify the entire line that begins with `const widget` so it looks like this:

```javascript
const widget = await code.createWidget(layout, Script.name(), iCloudInUse, custom)
```

The "Update code" feature never modifies the weather-cal.js file, so your customizations will remain even after you update. Just make sure not to use the "Reset widget" feature, or it will overwrite your code.

### Custom backgrounds
If you want to write your own code for the widget background, just declare a `background` method in your `custom` object. This method must have a single `widget` argument, which Weather Cal uses to pass the `ListWidget` object. If this method exists, it will override the background setting of your widget. Here's a simple example:

```javascript
const custom = {
  background(widget) {
    widget.backgroundColor = Color.black()
  },
}
```

### Custom items
You can create your own widget items or even override the functionality of a built-in item. Declare a method in the `custom` object with the name of the element you'd like to create or override. Give it has a single `column` argument, which represents the `WidgetStack` object that the item will be added to. For example:

```javascript
const custom = {
  item(column) {
    // Your code here
  },
}
```

You can use any of Weather Cal's shared objects and helper functions through the `code` object. For example, you can use the `provideText` function and the `format` object to display text using one of the built-in formats, like this:

```javascript
const custom = {
  item(column) {
    code.provideText("My text here", column, code.format.smallDate)
  },
}
```

This code will display "My text here" using the small date format that's specified in the preferences. 

Documentation for Weather Cal's helper functions will be available in the wiki once it is ready.

### Embed existing widgets
Weather Cal supports embedding other Scriptable widgets. This allows you to position them alongisde Weather Cal elements to create more flexible layouts. For example, showing Weather Cal, [PurpleAir Air Quality](https://github.com/jasonsnell/PurpleAir-AQI-Scriptable-Widget), and [Random Scriptable API](https://scriptable.app/gallery/random-scriptable-api) would normally take three separate widgets. By embedding the widgets into Weather Cal, we can acheive this with a single large widget and only one "Scriptable" label:

<img src="https://github.com/iceman73/Weather-Cal/blob/main/images/custom.jpg" width="350" height="352" alt="Screenshot of a Weather Cal widget with multiple embedded widgets">

Here's how it works:
- Before you start, [follow these directions](#custom-elements) to enable custom elements.
- Copy weather-cal-converter.js into Scriptable and run it.
- Choose a name. This is the word you'll be adding to the Weather Cal layout.
- Select the file containing the widget script.
- When it displays the code, use the share icon in the top right to copy the text.
- Open a Weather Cal widget script and paste the code into the custom object after the comment. If you're pasting multiple items, make sure to paste it after the previous comma but before the final bracket.
- In your Weather Cal layout, add the name of your new widget item.

__Note: Using the conversion script will almost certainly break the "Show widget preview" function in WeatherCal.__ Your widget should still render correctly on your home screen. If you're comfortable editing Javascript directly, you just need to remove code that detects when the widget is running in the Scriptable app (usually an if statement with `config.runsInWidget` or `config.runsInApp`).

## Credits

Weather Cal was originally developed by the contributors to [Weather Cal](https://github.com/glitzzzy/Weather-Cal). This fork maintains the original customization model and switches the weather backend to Open-Meteo. See the repository's original license for applicable code licensing terms.
