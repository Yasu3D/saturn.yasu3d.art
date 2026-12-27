# Adding Localization
SATURN is fully localizable. The current locale can be changed in the Test Menu, if more than one locale is available.

howto:
list of ids is too long to list  
copy en-US.sct, edit strings

## How to Localize
There are too many message keys to reasonably list here. I recommend copying the default locale, and manually replacing each message.

## Localized Message Format
New Lines are represented by `\n`.

If specific values need to be displayed in a message (Name, Id, etc.), they are represented by `$1`, `$2`, `$3`, etc.  
Refer to the default `en-US` locale to see if, and how many markers are used. 

Localized Messages support TextMeshPro rich text tags.

## Location
```file
StreamingAssets/
└── Locales/
```

## Structure
```file
Locales/
└── xx-XX.sct
```