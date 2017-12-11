Date formatting made easy with **AKUAH**. It provides feature to convert string to date, milliseconds to date, days from now & readable date.

**Create date from string**
```
AKDateUtilities.stringToDate(  selectedDate, "dd-MM-yyyy");
```
Return date in string format by passing string date with its format.    
    
**Convert date from one format to another**
```
AKDateUtilities.convertDate(now.toString(), "EEE MMM dd HH:mm:ss zzz yyyy", "dd-MMM-yyyy hh:mm:ss aa")
Result : 12-Feb-2017 02:35:14 PM
```     
Return date in string format by passing target date in string format with its format and your desired output format.    

    
    
**Get days from now by passed date**
```
AKDateUtilities.DaysFromNow(date1);
Result : 02
```
Return days from passed date.    
    
   
**Get days from now by passed date with option to add custom days**
```
AKDateUtilities.DaysFromNow(date1, 2);
Result : 04
```    
Returns days from passed date with additional days.    
    
    
**Get date in readable format**
```
AKDateUtilities.convertToReadableDate(mContext, selectedDate, "dd-MM-yyyy");
Result : In 3 days
```
Return days in readable format for past dates.

Some date formats to use:    
11/02/2017  -  dd/MM/yyyy    
11-Feb-2017 -  dd-MMM-yyyy    
2017-12-11T08:24:14Z - yyyy-MM-dd'T'HH:mm:ss'Z'    