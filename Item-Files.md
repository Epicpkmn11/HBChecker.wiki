# How to make a custom item file

The item files are json files, there is an example below, or you can look at the one in the [code](https://github.com/Epicpkmn11/DSi-HB-Checker/) for the one used for DSi CFW.

If you name your file `HBCheckerItems.json` it will be automatically loaded, however you can also manually load files of other names if `HBCheckerItems.json` can't be found

Example:
---
> JSON
```
{
  "1st Set": [
    "Item 1 \nThe first item in a list is used for determine if the rest of that list should be checked for and will not be checked for itself outside of the initial auto check",
    "Item 1 \nAfter the 'space backslash n' is a comment describing the item",
    "Item 2 \nYou do need to have a space followed by a 'backslash n' for the comment to work correctly",
    "Item 3",
    "Item 4;81977335",
    "Item 3 \nComments are not required, even when you have a checksum",
    "Item 2 \nAll Items and Sets except for the last one should have a comma at the end of their line"
  ],
  "2nd Set": [
    "Item 1 \nThis is used to determine what to check",
    "Item 1 \nItem 1s are cool",
    "Item 2 \nItem 2s are not",
    "Item 3 \nItem 3s are third"
  ],
  "3rd Set": [
    "Item 1 \nThis is used to determine what to check",
    "Item 1 \n Put a CRC-32 after a semicolon to check that CRC-32;9E370CC4",
    "Item 2 \nThis item will not have a CRC-32 check",
    "Item 3 \nThis item will have a CRC-32 check;DE000C2A"
  ]
}
```