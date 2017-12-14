The default log messages of the android gave 2 options for debug logging. 

    Log.e(String tag, String message);  

The problem in this is, you have to pass an custom tag (which normally passed as a tag variable with name of activity or similar text) & your message or error in string. In this, tag portion is generally for the identification of the activity or process where you are using logs.  
Like this  
    Log.e("USER_PROFILE",ex.toString());
  
  
  
**AKUAH** provides a simple solution for this logging with more detailed solution. 
It provides a more simple & clean solution for the logging. For example above given error will written as    

    AKLogFunctions.ErrorMessage(getClass(), "LOG ERROR", ex);

**Syntax**

    AKLogFunctions.ErrorMessage(Class cls, @Nullable String section, Exception e);


Here **getClass()** will converted to the current class name for easy debugging, in addition of this you can pass an section or tag with log (this parameter can be null) & finally pass your exception.

It will display the error log with complete class name with line number & exception, as following  

    ak.andro.app.akuhsampleapp.samples.LogMessagesActivity LOG ERROR (45):java.lang.ClassNotFoundException: This is a sample class not found exception



You can use AKLogFunctions for exception as    


    //e stands for exception    
    AKLogFunctions.ErrorMessage(getClass(), "LOG ERROR", e);    
    AKLogFunctions.DebugMessage(getClass(), "LOG DEBUG", e);    
    AKLogFunctions.InfoMessage(getClass(), "LOG INFO", e);
    AKLogFunctions.WarnMessage(getClass(), "LOG WARNING", e);
    AKLogFunctions.VerboseMessage(getClass(), "LOG VERBOSE", e);

 
Or you can use AKLogFunctions for custom string log messages as    


    AKLogFunctions.ErrorMessage(getClass(), "LOG ERROR", "THIS IS ERROR MESSAGE");    
    AKLogFunctions.DebugMessage(getClass(), "LOG DEBUG", "THIS IS DEBUG MESSAGE");        
    AKLogFunctions.InfoMessage(getClass(), "LOG INFO", "THIS IS INFO MESSAGE");    
    AKLogFunctions.WarnMessage(getClass(), "LOG WARNING", "THIS IS WARNING MESSAGE");    
    AKLogFunctions.VerboseMessage(getClass(), "LOG VERBOSE", "THIS IS VERBOSE MESSAGE");    


## ADVANCE IMPLEMENTATION   

From version 0.11 you can now enable/disable all log message from Library Setup inside application class. This made setting the builder in your application class is necessary for using log.    

    AKUniversalConfiguration.Builder config = new AKUniversalConfiguration.Builder(mContext);
    //Set this false to stop showing all messages 
    //DEFAULT VALUE IS TRUE
    config.EnagleLogMessages(true);   
    AKUniversalHelper.getInstance().init(config.build());


***
    
    
## SAVE & MAIL LOGS    
From version 1.1.0, you can save logs in temp memory of mobile. This log can be mailed with inner feedback mail. You have to setup mail code yourself & call function to attach log with your mail object.

Enable log to save in temp memory by passing true in **Builder config** object.    
    
    AKUniversalConfiguration.Builder config = new AKUniversalConfiguration.Builder(mContext);
    //  Set this false to stop showing all messages 
    config.EnagleLogMessages(true);   //  DEFAULT VALUE IS TRUE    
    
    //  ENABLE SAVING LOG IN TEMP MEMORY    
    config.SaveLogMessages(false);    //  DEFAULT VALUE IS FALSE
    AKUniversalHelper.getInstance().init(config.build());     
    
    
To send mail with this saved log, simply create your mail intent object & call **AKLogFunctions.AttachLogFile** function to attach log file with this mail intent object.
    
    Intent emailIntent = new Intent(Intent.ACTION_SEND);    
    ...
    //  THIS WILL ATTACH SAVED LOG IN FILE FORMAT TO THIS EMAIL INTENT
    AKLogFunctions.AttachLogFile(mContext, emailIntent);    
    
That's it, now execute this intent to start mail composer & you can see the attached file with mail.
