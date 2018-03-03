## App Version Checker
**AKUAH** can be used for checking any new update on Google Play Store. It will simply return you a flag with yes or no response. You may add your code according to these responses.    
    
    
### To check for your current app version on play store    

    AKUpdateChecker updateChecker = new AKUpdateChecker(mActivity);
    updateChecker.CheckForUpdate(new AKUpdateChecker.OnUpdateCallback() {
        @Override
        public void onUpdateFound(boolean foundUpdate) {
            Toast.makeText(mActivity, (foundUpdate ? "Update available" : "No update found"), Toast.LENGTH_SHORT).show();
        }
    });     
    
    


    
### To check app version for any other app     
    
    AKUpdateChecker updateChecker = new AKUpdateChecker(mActivity);    
    String packageName = "ak.andro.easyhtml";    // APP PACKAGE NAME    
    String version = "1.1.1";                    // APP VERSION    
    updateChecker.CheckForUpdate(packageName, version, new AKUpdateChecker.OnUpdateCallback() {
        @Override
        public void onUpdateFound(boolean foundUpdate) {
            Toast.makeText(mActivity, (foundUpdate ? "Update available" : "No update found"), Toast.LENGTH_SHORT).show();
        }
    });    
    
_If you are not getting any response in OnUpdateCallback(). Please check your logcat for any potential error message._    
    

***
    
    
# Ask For Rating
You can use *AKUAH* to ask users for ratings.    
Just add call for **ShowRatingDialog**    
    

    AKRatings.ShowRatingDialog(mContext);    
    
Following are the values for Rating Dialog    

| Section        | resource_key           | value type | default value  |
| ------------- |:-------------:| :-----:| :-----:|
| Rating Dialog Title      | rating_title | string | "Do you like this app ?" |
| Rating Dialog Message    | rating_message      | string |  "Like to share a feedback on play store ?" |
| Update Now Button        | rating_btn_accept      | string |   "Yeah" |
| Ask Later Button         | rating_btn_later       | string |   "Later" |
| Don't Show Again Button        | rating_btn_cancel      | string |   "Never" |
| Show dialog on every        | rating_after_every      | integer |   5 |
    
**rating_after_every** value is used to compare the app starting count to show rating dialog. Change it as per your need.    
To change labels & value use add resource in your _string.xml_ using the given resource_key.    
    

***

