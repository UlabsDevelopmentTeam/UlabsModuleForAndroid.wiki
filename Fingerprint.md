 이 API는 Android에서 제공하는 지문인증 API를 wrapping하여 구성한 것으로, 복잡한 로직들을 메소드에 전부 은닉시켰다. 이 API를 사용할 때는 순서대로 객체를 만들어서 순서대로 호출만 해주면 된다.
# 1. 권한설정 및 사용제한
 - 아래의 권한을 반드시 추가한다. 이 권한의 level은 normal이므로 API23 이상의 환경에서의 permission로직을 구현할 필요가 없다.
<pre><code>
&lt;uses-permission android:name="android.permission.USE_FINGERPRINT"/&gt;
</code></pre>
 - 이 API는 안드로이드 M(API23)이상에서만 동작한다.
# 2. 사용법
이 API는 두가지의 요소가 혼합되어 있다.
 1) 지문 인증에 이용할 Android key 생성로직
 2) 지문을 인식하고 그 결과를 리턴하는 로직<br><br>
이 로직들은 아래의 순서로 실행된다.<br>
key 생성 -> key의 유효성 검사 -> 지문 인식 -> 지문 인식 결과 리턴<br><br>
## 사용 방법
**1. 우선 KeyMaker 객체를 생성한다.** 이 객체는 singleton 형식으로 구현되어 있다. 그리고 단순히 **init(Context)** 를 호출한다. 그러면 키가 생성된다.
<pre><code>
KeyMaker keyMaker = KeyMaker.getInstance();
keyMaker.init(this);
</code></pre>
 이 과정에서 만약 보안설정(패턴,비밀번호,...)이 안되어 있거나, 저장되어 있는 지문이 없는 경우 키는 만들어지지 않는다. 이 때를 핸들링할 수 있는 callback은 다음과 같이 정의한다.
<pre><code>
keyMaker.setFailureCallback(new KeyMaker.KeyMakingFailureCallback() {
    @Override                                                        
    public void onKeyMakingFail(String errorMsg) {                   
        generalPreferenceManager.applyFingerprintLoginOnOff(false);  
    }                                                                
});                                                                  
</code></pre>
 이 과정은 splash에서 하는 것을 추천한다. 물론 구글의 예시에서는 로그인 액티비티에서 전부 실행된다. 그러므로 큰 상관은 없다.<br><br>
**2. 이 키가 유효한지를 검증한다.** 이 경우에도 단순히 **validate()** 를 호출하면 된다.
<pre><code>
boolean validated = KeyMaker.getInstance().validate();
if(validated){                                        
    showFingerprintDialog();//지문인식 가능한 component로 이동하는 로직 구현하면 됨.                          
}else{                                                
    Log.d("ljm2006","not validated......");           
}                                                     
</code></pre>
 이 과정을 거치고 나면 다음과 같은 방법으로 **Cipher객체**를 얻을 수 있다. 이 객체는 지문인증에 사용될 **CryptoObject 객체를 만드는데** 사용된다.
<pre><code>
KeyMaker.getInstance().getCipher();
//예시
fragment.setCryptoObject(new FingerprintManager.CryptoObject(KeyMaker.getInstance().getCipher()));
</code></pre>
이 과정은 로그인 하는 부분에서 구현하는 것을 추천한다.<br><br>
**3. 지문 인식을 받는 컴포넌트에서 **FingerprintUtil 객체**를 생성한다.** 이 때 **반드시 callback을 같이 생성**해야 한다. 보통 이 부분은 Dialog, Activity 형태로 구현된다. 그러므로 onResume(), onPause() 단계에서 지문을 읽을 준비와 읽기를 취소할 수 있게 구현할 수 있다. API는 예시를 참조하자.
<pre><code>
public class FingerprintDialogFragment extends DialogFragment implements FingerprintCallback{
                     //반드시 FingerprintCallback 을 구현한다.
    private FingerprintUtil fingerprintUtil;
    private FingerprintManager.CryptoObject cryptoObject;
   
//....
    public Dialog onCreateDialog(Bundle savedInstanceState) {
        fingerprintUtil = new FingerprintUtil(getActivity());
        fingerprintUtil.setOnFingerprintCallback(this);
        //.... 
    }

    @Override
    public void onResume() {
        super.onResume();
    //이 부분이 제일 핵심!!!
    //key를 가지고 만든 Cipher객체를 이용하여 Authenticate 하는 부분이다. 이 메소드가 실행되어야 비로소 지문인식을 받을 수 있다.
        fingerprintUtil.startReading(cryptoObject);
    }

    @Override
    public void onPause() {
        super.onPause();
        //화면이 꺼졌을 때나 이 컴포넌트가 종료되었을 때 지문을 인식하지 못하도록 하는 메소드이다.
        fingerprintUtil.stopReading();
    }

    @Override
    public void onAuthenticated() {
        //지문인식이 완료되었을 때 호출되는 callback
    }

    @Override
    public void onError(String errString) {
        //지문인식이 에러가 났을 때 호출되는 callback
    }

    //setter CryptoObject...
    public void setCryptoObject(FingerprintManager.CryptoObject cryptoObject) {
        this.cryptoObject = cryptoObject;
    }
//......  
}
</code></pre>
# 3. 추가 구현 사항(Optional)
1) hardware 존재 유무 체크, 기기에 지문이 생성되어 있는지 체크
<pre><code>
fingerprintUtil.isFingerprintAvailable() -> 지문 인식 hardware가 있는지 여부 리턴
fingerprintUtil.hasFingerprint() -> 지문이 단말기에 저장되어 있는지 여부 리턴
</code></pre>
2) handler + 사용자 정의 callback 사용
<pre><code>
//예시 -> 지문 인증 fragment라고 가정.
private FingerprintRecognizeSuccessCallback callback;//사용자 정의 callback

//callback setter...
public void setFingerprintRecognizeSuccessCallback(FingerprintRecognizeSuccessCallback callback) {
     this.callback = callback;
}

//사용자 정의 Handler
private Handler resultHandler = new Handler(){           
    @Override                                            
    public void handleMessage(Message msg) {             
        switch (msg.what){                               
            case 0:{                                     
                dismiss();                               
                callback.onFingerprintRecognizeSuccess();//callback을 호출한다.
                break;                                   
            }                                            
        }                                                
    }                                                    
};

@Override                                          
public void onAuthenticated() {                    
    resultHandler.sendEmptyMessageDelayed(0, 1000);//Handler를 호출한다.
}
//=================LoginActivity========================
fragment.setFingerprintRecognizeSuccessCallback(this);//callback 구현.
                                       
    @Override
    public void onFingerprintRecognizeSuccess() {
        //지문 인증이 성공하면 이 메소드가 실행됨.
        //이 때 로그인 되는 로직을 구현하면 된다.
    }
</code></pre>
