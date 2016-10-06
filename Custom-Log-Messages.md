The default log messages of the android gave 2 options for debug logging. 

`Log.e(String tag, String message);`

The problem of this is you have to pass an custom tag (which normally passed as a tag variable with name of activity or similar text) & your message or error in string. In this, tag portion is generally for the identification of the activity or process where you are using logs.  
Like this  
`Log.e("USER_PROFILE",ex.toString());`



**AKUAH** provides a simple solution for this logging with more detailed solution. 
It provides a more simple & clean solution for the logging. For ex