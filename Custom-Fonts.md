With **AKUAH** you can set font to your TextView, EditText & Buttons. Setting font with **AKUAH** is as simple as counting 1 2 3.

Here is an example:
```
 AKTextUtilities.setTypeFace(mActivity, "fonts/OpenSans-Light.ttf", R.id.textview_1);
```
This will set the font to the textview with the id "R.id.textview_1".

There are more ways available to set font on your controls.  
  
  
**Set directly on view**
```
AKTextUtilities.setTypeFace(mActivity, "fonts/OpenSans-Light.ttf", my_button);
```
Here "my_button" is the button we are setting our font on.


**Set by id inside a container view**
```
AKTextUtilities.setTypeFace(mActivity, "fonts/OpenSans-Light.ttf", my_container, R.id.my_edittext);
```

**Set font on multiple views with single statement**
```
AKTextUtilities.setTypeFace(mActivity, "fonts/OpenSans-Light.ttf", R.id.textview_1, R.id.textview_2, R.id.textview_3);
AKTextUtilities.setTypeFace(mActivity, "fonts/OpenSans-Light.ttf", button_1, button_2, edittext_1);
```
**AKUAH** provides variable args feature in these two format. You can either pass multiple ids or multiple views to set their fonts in a single statement.
   
***   
   
From version **1.1.2**, you can define path of your font folder, from library setup methods inside application class file.  
    

To pass your font directory path in **Builder config** object.    
    
    AKUniversalConfiguration.Builder config = new AKUniversalConfiguration.Builder(mContext);
    //  Set font directory path
    config.SetFontPath("fonts/")   //  FONT DIRECTORY PATH INSIDE ASSETS FOLDER
   
   
You can still pass the directory path with the font name when calling **setTypeFace** methods, if you don't want to declare font directory path inside global config or have multiple font folders.