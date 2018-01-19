# ActivityDetector
 - ActivityDetector는 MainActivity가 foreground/background 상태인지를 알아보기 위해 처음 고안했다. 
 - 이 클래스는 액티비티가 start, stop, destroy 상태일 때 ActivityDetectionCallback을 발생시키며, 이 callback에 맞춰서 액티비티의 상태에 맞춘 로직을 실행 할 수 있다.
 - 앱이 background에서 foreground로 돌아오게 된 경우를 값으로 확인 할 수 있으며, 이를 이용하여 앱이 background->foreground 인 상태일 때의 로직을 실행시킬 수 있게 된다.
## 사용법
 - ActivityDetector는 Singleton으로 구현했다.
 - 이를 사용하기 위해서는 아래의 예시 처럼 Application class에 등록해야한다.
<pre><code>
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        ActivityDetector.getDetector(this).register();
    }

    @Override
    public void onTerminate() {
        super.onTerminate();
        ActivityDetector.getDetector(this).unregister();
    }
}
</code></pre>
## ActivityDetectionCallback 등록
 - ActivityDetectionCallback을 등록하면 어떤 액티비티가 start, stop, destroy 상태인지 알 수 있다.
 - ActivityDetectionCallback을 Activity에 implement 하고 ActivityDetector의 아래의 예시처럼 등록하면 된다.
<pre><code>
public class TestActivity extends Activity implements ActivityDetectionCallback {
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_test);
        ActivityDetector.getDetector((Application) getApplicationContext()).setDetectionCallback(this);
    }

   @Override
    protected void onDestroy() {
        super.onDestroy();
        //callback 제거, 2.3.1 부터 추가
        ActivityDetector.getDetector((Application) getApplicationContext()).removeDetectionCallback();
    }

   @Override
    public void onActivityStartDetected(String activityName) {
        Log.d("ljm2006", "Activity Start -> " + activityName);
    }

    @Override
    public void onActivityStopDetected(String activityName) {
        Log.d("ljm2006", "Activity Stop -> " + activityName);
    }

    @Override
    public void onActivityDestroyDetected(String activityName) {
        Log.d("ljm2006", "Activity Destroy -> " + activityName);
    }
}
</code></pre>
## Background -> Foreground 상태로 돌아갈 때 상태 확인
 - ActivityDetector 에 있는 getAppStatus() API를 onStart()에서 호출하면 아래의 상수 값중 하나를 얻는다.
<pre><code>
    public static final int ACTIVITY_RETURNED_TO_FOREGROUND = 1; // back->foreground 상태로 돌아올 때 리턴
    public static final int ACTIVITY_FOREGROUND = 2; // foreground 상태일 때 리턴
    public static final int ACTIVITY_BACKGROUND = 0; // background 상태일 때 리턴
</code></pre>
 - 여기서 ACTIVITY_RETURNED_TO_FOREGROUND 값이 리턴되었을 때 로직을 구성하면 background->foreground로 돌아가는 시점에서 일어나는 행동을 구현할 수 있다. (예를 들어 잠금화면 나타내기 같은 것)
<pre><code>
 @Override
    protected void onStart() {
        super.onStart();
        Log.d("ljm2006", "runningAppCount : " + 
                                ActivityDetector.getDetector((Application) getApplicationContext()).getAppStatus());
        //broadcast, startActivity.....etc...
    }                                                                                                                     
</code></pre>



