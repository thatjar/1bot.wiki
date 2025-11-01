# Category: Utility Commands

## /weather

Get the current weather information for a location (sky status, temperature, feels-like temperature, wind speed and direction, humidity, alerts) via [Pop Cat API](https://popcat.xyz/api).

**Options:**  
`location` (required): The location to get weather information for.

**Cooldown:** 3 uses every 25 seconds per channel.

**Usable everywhere.**

## Command group: /convert

A group of commands to quickly convert between metric and imperial units, as well as currencies.  
**Usable everywhere.**

## /convert temperature

Convert temperatures between Celsius and Fahrenheit.

**Options:**  
`temperature` (required): The temperature to convert. Assumed to be in the opposite unit of the target unit.  
`to` (required): The target unit to convert to.

## /convert distance

Convert distances between kilometers and miles.

**Options:**  
`distance` (required): The distance to convert. Assumed to be in the opposite unit of the target unit.  
`to` (required): The target unit to convert to.

## /convert length

Convert lengths between centimetres and inches.

**Options:**  
`length` (required): The length to convert. Assumed to be in the opposite unit of the target unit.  
`to` (required): The target unit to convert to.

## /convert weight

Convert weights between kilograms and pounds.

**Options:**  
`weight` (required): The weight to convert. Assumed to be in the opposite unit of the target unit.  
`to` (required): The target unit to convert to.

## /convert currency

Convert currencies between two currencies using exchange rates from [ExchangeRate-API](https://www.exchangerate-api.com/).

**Options:**  
`amount` (required): The amount to convert.  
`from` (required): The currency code to convert from.  
`to` (required): The currency code to convert to.

**Cooldown:** 2 uses every 10 seconds per channel.

## /lyrics

Get the lyrics of a song via [LRCLIB](https://lrclib.net/).

**Options:**  
`query` (required): The song query to search for.

**Cooldown:** 2 uses every 15 seconds per channel.

**Usable everywhere.**

## /translate

Translate text between languages via Google Translate.

**Options:**  
`text` (required): The text to translate.  
`to` (optional): The language to translate to. Default: English.  
`from` (optional): The language to translate from. Default: Auto-detect.

**Cooldown:** 2 uses every 30 seconds per channel.

**Usable everywhere.**

## Translate to English (Context Menu)

[Message context menu command](home#context-menu-commands) to translate a message to English.

**Cooldown:** 2 uses every 30 seconds per channel.

**Usable everywhere.**

## /define

Get the definition of a term from [Wiktionary](https://en.wiktionary.org/) via [Dictionary API](https://dictionaryapi.dev/).

**Options:**  
`term` (required): The term to define.

**Cooldown:** 3 uses every 20 seconds per channel.

**Usable everywhere.**

## /charinfo

Get information about characters (Unicode name, codepoint etc).

**Options:**  
`characters` (required): The characters to get information about. Up to 20 characters allowed.

**Cooldown:** 3 uses every 20 seconds per channel.

**Usable everywhere.**

## /emoji

Create an emoji from an image URL.

**Options:**  
`url` (required): The emoji image link. Must be a direct link to an image file (PNG, JPEG, GIF, or WEBP).  
`name` (required): The name of the emoji. Must be between 2-32 characters in length.

**Permissions Required:** Create expressions.

**Cooldown:** 2 uses every 20 seconds per channel.

**Usable in:** Servers only.

## /urban

Get the definition of a term from [Urban Dictionary](https://www.urbandictionary.com/).

**Options:**  
`term` (required): The term to define.

**Cooldown:** 3 uses every 20 seconds per channel.

**Usable everywhere.**

## /worldclock

Get the current time in any timezone. Also shows UTC offset and Daylight Saving Time (DST) if applicable.

**Options:**  
`timezone` (required): The timezone name to get the current time for (e.g. "America/New_York")
