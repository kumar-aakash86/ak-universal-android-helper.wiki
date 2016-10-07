The default log messages of the android gave 2 options for debug logging. 

`Log.e(String tag, String message);`

The problem in this is, you have to pass an custom tag (which normally passed as a tag variable with name of activity or similar text) & your message or error in string. In this, tag portion is generally for the identification of the activity or process where you are using logs.  
Like this  
`Log.e("USER_PROFILE",ex.toString());`
  
  
  
**AKUAH** provides a simple solution for this logging with more detailed solution. 
It provides a more simple & clean solution for the logging. For example above given error will written as  
`LogFunctions.ErrorMessage(getClass(), "LOG ERROR", ex);'

Syntax  
`LogFunctions.ErrorMessage(Class cls, @Nullable String section, Exception e);'


Here **getClass()** will converted to the current class name for easy debugging, in addition of this you can pass an section or tag with log (this parameter can be null) & finally pass your exception.

It will display the error log with complete class name with line number & exception, as following  

`ak.andro.app.akuhsampleapp.samples.LogMessagesActivity LOG ERROR (45):java.lang.ClassNotFoundException: This is a sample class not found exception`