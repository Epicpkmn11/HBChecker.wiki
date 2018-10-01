# How to make a custom item file

The item files are json files, there is an example below, or you can look at the one in the [code](https://github.com/Epicpkmn11/DSi-HB-Checker/) for the one used for DSi CFW.

If you name your file `HBCheckerItems.json` it will be automatically loaded, however you can also manually load files of other names if `HBCheckerItems.json` can't be found

---
> JSON
```
{
  "Set 1": [
    "Item 1 \nThe first item in a list is used for determine if the rest of that list should be checked for and will not be checked for itself outside of the initial auto check",
    "Item 1 \nAfter the 'backslash n' is a comment describing the item",
    "Item 2 \nAll Items and Sets except for the last one should have a comma at the end of their line"
	],
  "Set 2": [
    "Item 1 \nThis is used to determine what to check",
    "Item 1 \nItem 1s are cool",
    "Item 2 \nItem 2s are not",
    "Item 3 \nItem 3s are third"
	]
}
```