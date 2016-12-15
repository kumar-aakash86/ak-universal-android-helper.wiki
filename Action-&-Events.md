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