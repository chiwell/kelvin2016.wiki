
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
	<locale lang="zh" name="中文名字" thumb="" description="中文描述" />
</info> 

``` 
 Attribute | Explanation 
---|---
type | defined in [DecorationType](/documents/content_config/TypeDefinition.md)


####StickerTransformInfo

``` 
<transformInfo rotation=“0.0" centerOffset=“100, -100“ baseScale="80" maxSize=“100" />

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
<bubbleInfo frame=“0,0,100,30” font="" text="text" color=“#ff0000ff” direction=“Right” >
	<locale lang="en" font="Helvetica" text="WTF!" color="#000000ff" />
	<locale lang="ko" font="Helvetica" text="에라이" color="#000000ff" />
	<locale lang="zh" font="Helvetica" text="我了个去！!" color="#000000ff" />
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
scaleMode | describe how to scale content to fit it’s frame, defined in [ScaleMode](/documents/content_config/TypeDefinition.md)


####ExpressionTriggerInfo

``` 
<triggle type="Expression" expression="MouthAh" threshold="0.5" />
``` 
 Attribute | Explanation 
---|---
type | identify what type of triggle it is, here need to **Expression**
expression | means which expression will triggle to play the animation, defined in "ExpressionType"
threshold | means the expression threshold value, if you set [ExpressionType](/documents/content_config/TypeDefinition.md) to “MouthAh”, 0.1, means little Ah, 1.0 means big mouth Ah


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
<info name="theme" style="Cute" uuid="poof_01" thumb=“theme_t.png" description="description" />
``` 
 Attribute | Explanation 
---|---
name | means the theme’s name
style | means the theme’s type, for future use
uuid | means the theme ’s unique id 
thumb | means the thumbnail image name, we may have “@2x” or “@3x”, when we fill this value, no need contains “@2x” or “@3x”
description | means the description of this theme





















