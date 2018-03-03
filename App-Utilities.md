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