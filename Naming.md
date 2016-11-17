Content Prefix
------------------

 ContentType | Prefix
---|---
Sticker | 00
Hat | 01
Eye | 02
Nose | 03
Foreground | 04 
Combo | cb

Content Folder Suffix
------------------
```
.scnassets
```


Sticker & Accessory Naming
------------------

 Content | Example | Requirement | Summary
---|---|---|---|---
config file | config.xml | require
thumbnail @2x | 00_000001_t@2x.png | require | size 114 * 114
thumbnail @3x | 00_000001_t@3x.png | require | size 171 * 171
default image | 00_000001.png | require
intro animation frame | 00_000001_intro_01.png | optional
neutral animation frame | 00_000001_neutral_01.png | optional
trigger animation frame | 00_000001_01_01.png | optional
trigger hold animation frame | 00_000001_01_hold_01.png | optional
sound file | rain.mp3 | optional | .wav, .mp3, .aif


Combo Naming
------------------

 Content | Example | Requirement | Summary
---|---|---|---|---
config file | config.xml | require
thumbnail @2x | 00_000001_t@2x.png | require | size 170 * 170
thumbnail @3x | 00_000001_t@3x.png | require | size 255 * 255











