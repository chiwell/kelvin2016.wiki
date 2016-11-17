Accessory Config Example
------------------

```
<data>
	<decoration dataType="Image" facialPart="Hat" >
		<info name="01_000001" uuid="01_000001" description="01_000001" category="0" thumb="01_000001_t.png" type="Accessory" />
		<modelOffset y="0.0" x="0.0" z="0.14897" />
		<modelScale y="1.0" x="1.0" z="1.0" />
		<visible value="true" />
		<lEye y="0.3" x="0.2" />
		<rEye y="0.3" x="0.6" />
		<image name="01_000001.png" />
		<faceDeformType name="None" />
		<introAnimation gapFrameCount="0" >
			<image name="01_000001_intro_01.png" />
			<image name="01_000001_intro_02.png" />
			<image name="01_000001_intro_03.png" />
		</introAnimation>
		<neutralAnimation gapFrameCount="0" >
			<image name="01_000001.png" />
			<image name="01_000001_neutral_01.png" />
			<image name="01_000001_neutral_02.png" />
			<image name="01_000001_neutral_03.png" />
		</neutralAnimation>
		<animations>
			<animation looping="false" name="1" objectTrackCompatible="false" objectTrackGapFramesCount="0" reversible="false" type="ImageSequence" >
				<triggle expression="MouthAh" threshold="0.5" repeatTimes="1" type="Expression" />
				<images gapFrameCount="0" faceDeformType="BigEye" >
					<image name="01_000001.png" />
					<image name="01_000001_01_01.png" sound="ding.wav" />
					<image name="01_000001_01_02.png" />
					<image name="01_000001_01_03.png" />
				</images>
				<holdImages gapFrameCount="0" faceDeformType="BigEye" >
					<image name="01_000001_01_hold_01.png" />
					<image name="01_000001_01_hold_02.png" />
					<image name="01_000001_01_hold_03.png" />
				</holdImages>
			</animation>
			<animation looping="true" name="neutral" objectTrackCompatible="true" objectTrackGapFramesCount="0" reversible="false" type="ImageSequence" >
				<images gapFrameCount="0" >
					<image name="01_000001.png" />
					<image name="01_000001_neutral_01.png" />
					<image name="01_000001_neutral_02.png" />
					<image name="01_000001_neutral_03.png" />
				</images>
			</animation>
		</animations>
	</decoration>
</data>
```















