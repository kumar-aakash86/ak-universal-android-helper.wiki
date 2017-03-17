Use **AKUAH** to format your TextView with advance text styling. With this you can style your text & can also implement text click on multiline TextView.

**AKUAH** Text Utility supports styling text with underline, bold, italic, relative text resizing, strikethrough, text color, text background color, superscript & subscript.

Setup
---- 
```
AKTextUtilities.TextStyler textStyler = new AKTextUtilities.TextStyler();
textStyler.Init("Here goes your full text");
textStyler.setItalic("your");
textStyler.applyStyle(tv_styling_text);
```    
Setting up text styling is super easy with **AKUAH**. Create an object of `AKTextUtilities.TextStyler` and call `Init("<your full text>")`. Then setup your desired style on textStyler object & apply style on your textview.    
That's it, you are good to go. In above example, output will be "Here goes **your** full text".

Match Exact Text    
----
If you want to match text to apply style, use:
```
textStyler.doMatchExactly(true);     //Match text exactly (default false)
```

Overlook String/Characters
----
If you want to overlook some string/character to overlook when applying style, you can user `OverlookItem` method
```
textStyler.setOverlookItems(new String[]{","});   //This will overlook ',' when matching text to apply styling.
```    
This method is useful in many cases. For example, if you have a text with "," characters like "hi, hello, bye etc.". Here if you want to applying bold to 'hi', with **doMatchExactly** true, then it will be difficult as 'hi' is with ','(comma). In this case you can pass characters you want to overlook so output would be like '**hi**,'.


**Available Options**    
----
```
//AKTextUtilities.TextStyler supports method chaining
new AKTextUtilities.TextStyler()
	.Init(getString(R.string.msg_long_text))                //Set full text to be set on TextView
	.OverlookItems(new String[]{","})                       //Set array of String to overlook while applying style
	.MatchExactly(false)                                    //Match text exactly or apply style on all occurance
	.setUnderline("<text to underline>")                    //Enter text to underline
	.setBold("<text to bold>")                              //Enter text to bold
	.setItalic("<text to italic>")                          //Enter text to italic
	.setSize(2f, "<text to resize>")                        //Enter relative size in float with text to resize
	.setStrikethrough("<text to strikethrough>")            //Enter text to strikethrough
	.setSuperscript("<text to superscript>")                //Enter text to superscript
	.setSubscript("<text to subscript>")                    //Enter text to subscript
	.setColor(Color.RED, "<text to forground-color>")       //Enter color & text to apply that color in foreground
	.setBGColor(Color.GREEN, "<text to background-color>")  //Enter color & text to apply that color in background
	.applyStyle((TextView) findViewById(R.id.tv_styling_text));
```    



# Text Click
**AKUAH** TextStyler also have text click support. Just set the click method & text to click on `textStyler`.
```
AKTextUtilities.TextStyler textStyler = new AKTextUtilities.TextStyler();
textStyler.Init("User can click here");
textStyler.setClickListener(new TextClicker() {
            @Override
            public void TextClicked(View view, CharSequence text) {
                Toast.makeText(getApplicationContext(), "You clicked : "+text, Toast.LENGTH_SHORT).show();
            }
        }, "click");
textStyler.applyStyle(tv_styling_text);
```
Set the click listener on text with text to click on & apply text to click on. Here TextView shows up with `User can click here`, in which `click` word in clickable by user.    
    
You can set link text underline on/off & link color with following methods.
```
textStyler.setLinkUnderline(true);             // Enable/Disable link underline (default is true)
textStyler.setLinkColor(Color.RED);            // Set link text color (default is blue)
```

# Advance Note
**Variable Args Feature**    
All of these function of `AKTextUtilities.TextStyler` supports variable args feature. Means you can pass multiple text in the single line in any of these function. For Example
```
textStyler.setUnderline("this", "that");          //This is set underline below both this & that text
```

**Customizable Match Exactly**    
If you need to apply `doMatchExactly` as true on one style & as false on another style. You can do that by calling `doMatchExactly` before different styles. For Example
```
textStyler.doMatchExactly(false);           // Do not match exact text
textStyler.setUnderline("the");             // This will set underline below all "the" occurance like the, these, them etc
textStyler.doMatchExactly(true);            // Do match exact text
txtStyler.setBold("the");                   // This will bold only "the" text. 
```


# Known Issues
`AKTextUtilities.TextStyler` can not apply style on text with spaces when `doMatchExactly` set as true. If you want to apply this on text with spaces like "**AAKASH KUMAR**", you have to set `doMatchExactly` false.