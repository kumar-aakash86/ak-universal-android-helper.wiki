You can use **AKUAH** to detect the shake event on activity.

**DETECT SHAKE**    

To detect shake event do the following    

**onCreate**

    Activity mActivity;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        ...
        mActivity = this;
        AKActionEvents.SetShakeListener(mActivity, new AKShakeListener() {
            @Override
            public void shakeDetected(boolean shaked) {
                Toast.makeText(mActivity, (shaked ? "DEVICE SHOOK" : "SHAKE FINISHED"), Toast.LENGTH_LONG).show();
            }
        });
    }


**onResume**    

    @Override
    protected void onResume() {
        super.onResume();
        AKActionEvents.StartListening();
    }


**onPause**

    @Override
    protected void onPause() {
        super.onPause();
        AKActionEvents.StopListening();
    }    
    
    

**CUSTOM SHAKE THRESHOLD**    
From version 1.1.1, you can now setup custom shake threshold for your application. Just add SHAKE THRESHOLD GRAVITY in you applicsation when setting up the listener.
        
    // ADD THRESHOLD VALUE IN LISTENER
    // DEFAULT VALUE IS 5.7f
    AKActionEvents.SetShakeListener(mActivity, 20f, new AKShakeListener() {
        @Override
        public void shakeDetected(boolean shaked) {
            Toast.makeText(mActivity, (shaked ? "DEVICE SHOOK" : "SHAKE FINISHED"), Toast.LENGTH_LONG).show();
        }
    });