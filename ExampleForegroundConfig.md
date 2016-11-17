Foreground Config Example
------------------

```
<data>
	<decoration>
		<info name="04_000001" uuid="04_000001" description="04_000001" category="0" thumb="04_000001_t.png" type="Sticker" />
		<visible value="true" />
		<trackable value="true" />
		<image name="04_000001.png" />
		<introAnimation gapFrameCount="0" >
			<image name="04_000001_intro_01.png" />
			<image name="04_000001_intro_02.png" />
			<image name="04_000001_intro_03.png" />
		</introAnimation>
		<neutralAnimation gapFrameCount="0" >
			<image name="04_000001.png" />
			<image name="04_000001_neutral_01.png" />
			<image name="04_000001_neutral_02.png" />
			<image name="04_000001_neutral_03.png" />
		</neutralAnimation>
		<animations>
			<animation looping="false" name="1" objectTrackCompatible="false" objectTrackGapFramesCount="0" reversible="false" type="ImageSequence" >
				<triggle expression="MouthAh" threshold="0.5" repeatTimes="1" type="Expression" />
				<images gapFrameCount="0" >
					<image name="04_000001.png" />
					<image name="04_000001_01_01.png" sound="ding.wav" />
					<image name="04_000001_01_02.png" />
					<image name="04_000001_01_03.png" />
				</images>
				<holdImages gapFrameCount="0" >
					<image name="04_000001_01_hold_01.png" />
					<image name="04_000001_01_hold_02.png" />
					<image name="04_000001_01_hold_03.png" />
				</holdImages>
			</animation>
			<animation looping="true" name="neutral" objectTrackCompatible="true" objectTrackGapFramesCount="0" reversible="false" type="ImageSequence" >
				<images gapFrameCount="0" >
					<image name="04_000001.png" />
					<image name="04_000001_neutral_01.png" />
					<image name="04_000001_neutral_02.png" />
					<image name="04_000001_neutral_03.png" />
				</images>
			</animation>
		</animations>
		<placeInfo horizontalAlign="Center" scaleMode="AspectFillInside" verticalAlign="Center" margin="0.0" />
	</decoration>
</data>
```















