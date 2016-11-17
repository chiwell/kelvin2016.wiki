
####DecorationLocaleInfo

``` 
<locale lang="en" name="English name" thumb="" description="English description" />

``` 
 Attribute | Explanation 
---|---
lang | language hint defined in [Language](/documents/content_config/TypeDefinition.md)
name | localized name 
thumb | localized thumbnail 
description | localized description 


####DecorationInfo

``` 
<info name="01_000001" type="Sticker" uuid="01_000001" thumb="01_000001_t.png" description="01_000001" >
	<locale lang="en" name="English name" thumb="" description="English description" />
	<locale lang="ko" name="Korean name" thumb="" description="Korean description" />
	<locale lang="zh" name="ä¸­æ–‡åå­—" thumb="" description="ä¸­æ–‡æè¿°" />
</info> 

``` 
 Attribute | Explanation 
---|---
type | defined in [DecorationType](/documents/content_config/TypeDefinition.md)


####StickerTransformInfo

``` 
<transformInfo rotation=â€œ0.0" centerOffset=â€œ100, -100â€œ baseScale="80" maxSize=â€œ100" />

``` 

 Attribute | Explanation 
---|---
rotation | means the sticker rotation value
centerOffset | means the offset from sticker center to tracker center
baseScale | means faceScale, this value will mapping to the maxSize, so when faceScale change to another value, we can calculate the relative sticker size
maxSize | means max edge length for the sticker, for example: maxSize = max(stickerWidth, stickerHeight)


####BubbleLocalizedInfo
``` 
<locale lang="en" font="Helvetica" text="WTF!" color="#000000ff" />
``` 
 Attribute | Explanation 
---|---
lang | language
font | the font name
text | the text in text bubble 
color | the text color string representation, composite by ARGB(alpha, red, green, blue)


####BubbleInfo

``` 
<bubbleInfo frame=â€œ0,0,100,30â€ font="" text="text" color=â€œ#ff0000ffâ€ direction=â€œRightâ€ >
	<locale lang="en" font="Helvetica" text="WTF!" color="#000000ff" />
	<locale lang="ko" font="Helvetica" text="ì—ë¼ì´" color="#000000ff" />
	<locale lang="zh" font="Helvetica" text="æˆ‘äº†ä¸ªåŽ»ï¼!" color="#000000ff" />
</bubbleInfo>

``` 
 Attribute | Explanation 
---|---
frame | text rect in the image, composite by (x, y, width, height)
font | the font name
text | the text in text bubble 
color | the text color string representation, composite by ARGB(alpha, red, green, blue)
direction | the bubble anchor direction, please reference [BubbleDirection](/documents/content_config/TypeDefinition.md) values


####ForegroundPlaceInfo

``` 
<placeInfo horizontalAlign="Center" verticalAlign="Center" margin="0" scaleMode="AspectFillInside" >
``` 
 Attribute | Explanation 
---|---
horizontalAlign | foreground align horizontally, defined in [HorizontalAlign](/documents/content_config/TypeDefinition.md)
verticalAlign | foreground align vertically, defined in [VerticalAlign](/documents/content_config/TypeDefinition.md)
margin | margin value to the edge
scaleMode | describe how to scale content to fit itâ€™s frame, defined in [ScaleMode](/documents/content_config/TypeDefinition.md)


####ExpressionTriggerInfo

``` 
<triggle type="Expression" expression="MouthAh" threshold="0.5" />
``` 
 Attribute | Explanation 
---|---
type | identify what type of triggle it is, here need to **Expression**
expression | means which expression will triggle to play the animation, defined in "ExpressionType"
threshold | means the expression threshold value, if you set [ExpressionType](/documents/content_config/TypeDefinition.md) to â€œMouthAhâ€, 0.1, means little Ah, 1.0 means big mouth Ah


####AngleTriggerInfo

``` 
<triggle type="Angle" lookDirection="Right" threshold="12" />
``` 
 Attribute | Explanation 
---|---
type | means identify what type of triggle it is, here Should be **Angle**
lookDirection | means look to which direction to triggle that animation, defined in [LookDirection](/documents/content_config/TypeDefinition.md)
threshold | means the face rotation threshold in degree, value from 0 to 18, (for all directions)


####ThemeInfo

``` 
<info name="theme" style="Cute" uuid="poof_01" thumb=â€œtheme_t.png" description="description" />
``` 
 Attribute | Explanation 
---|---
name | means the themeâ€™s name
style | means the themeâ€™s type, for future use
uuid | means the theme â€™s unique id 
thumb | means the thumbnail image name, we may have â€œ@2xâ€ or â€œ@3xâ€, when we fill this value, no need contains â€œ@2xâ€ or â€œ@3xâ€
description | means the description of this theme





















