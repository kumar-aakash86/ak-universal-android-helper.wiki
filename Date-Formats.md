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
Java Date Object   -  EEE MMM dd HH:mm:ss zzz yyyy    
   
***   
   
From version **1.1.2**, new functions named **getDateDifferences** added to the _DateUtilities_. This method will take two date parameters & result the time differences between them. You can pass either dates or long millies to these methods to get differences between two dates.   
Output will be 
* _null_ if, first datetime is after the second datetime
* long array if, first datetime is before the second datetime.

**Getting difference between two dates**
```
// startDate = 15/02/2018 13:19:46
// endDate   = 20/02/2018 00:00:33
long[] differences = AKDateUtilities.getDateDifferences(startDate, endDate);
Result : differences is a long array with the length of 5 as follows
[0] = days, [1] = hours, [2] = minutes, [3] = seconds, [4] = milliseconds   
   
So when printing these values using following command,   
difference[0] + " days or " + difference[1] + " hours or " + difference[2] + " minutes or " + difference[3] + " seconds or "+ difference[4] + " milliseconds"   
result will be
> 4 days or 106 hours or 6400 minutes or 384047 seconds or 384047000 milliseconds   
   

_note - All values are the total values in respective manner. To get the exact output in "day hour minute second" format please see example.
```    
    
   
There are some contants added inside **AKDateUtilities** class to help you in calculating the date time. These are _SECONDS_IN_MILLIS_, _MINUTES_IN_MILLIES_, _HOURS_IN_MILLIES_ & _DAYS_IN_MILLIES_.