If for some reason the Septima Search box is positioned in a bad or undesired position, a custom s4.css file must be created
  
1: Create a file named appbase/spatialmap/css/custom/s4.css (You may want to copy the standard s4.css which you will find in modules/thirdparty/septima/s4/css/s4.css)

2: Edit the custom s4.css file to reflect your changes. Most often it's the top of the search box you want to change
```css
  .inputcontainer {
      top:5px;
  }
```

3: Update your custom tool to include your custom s4.css
```xml
<tool type="plugin">
	<requires>
		<include src="[module:s4.dir]/tools/s4-requires.xml" nodes="/tool/requires/*" mustexist="true"/>
		<file type="css" name="/css/custom/s4.css" />
	</requires>
```
