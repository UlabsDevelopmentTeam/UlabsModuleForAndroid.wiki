 이 API는 volley 라이브러리를 wrapping하여 만든 것이다. 요청을 하고자 할 때마다 만들어야 하는 Request<T> 객체로 인한 불편함을 해소하고자 함에 의의가 있다.<br>
 이 API는 추후에 기능 필요 여부에 따라 확장될 것이다.

 version 6.0.0 이상 부터는 통신에러 발생시 통신이 성공할 때 까지 재시도하는 로직이 추가되었다.<br>
이에 따라 retry 기능을 설정할 수 있는 API가 추가 되었다. 

 version 6.3.0 이상 부터는 재시도 횟수를 api호출시 설정할 수 있도록 변경되었으며, 클라이언트에서 재시도 횟수를 제한하기 위해 불필요한 로직을 구현할 필요가 없어졌다. default retry 횟수는 3번으로 설정되어 있다.

# 1. 권한 설정. 
 - 아래의 소스코드를 Manifest에 추가.
```Xml
<uses-permission android:name="android.permission.INTERNET"/>
```
# 2. 사용법(예시)
```Java
public class MainActivity extends AppCompatActivity implements OnNetworkResponseListener{
    //통신 결과를 받기 위해선 OnNetworkResponseListener 를 반드시 구현한다
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        //단순 호출.
        UlabsNetwork.getInstance(this).requireStringData(UlabsNetwork.METHOD_GET, "http://www.google.com");

        //요청에 파라미터가 필요한 경우.
        HashMap<String,String> params = new HashMap<String, String>();
        params.put("name","ljm");
        params.put("age","28");
        UlabsNetwork.getInstance(this).requireStringData(UlabsNetwork.METHOD_POST, "http://httpbin.org/post", params);

    }
    
    @Override
    public void onResume(){
        super.onResume();
        UlabsNetwork.getInstance(this).setOnNetworkResponseListener(this);//리스너 구현
    }

    @Override
    public void onResponse(String requestURL, String result) {
        Log.d("ljm2006","requestURL : " + requestURL + " result : " + result);
    }

    @Override
    public void onErrorResponse(String result) {
        Log.d("ljm2006", result);
    }
    // 6.0.0 이후 추가된 콜백
    @Override
    public void onTimeOut(String url) {
    }

    @Override
    public void onRetry(String url) {
        
    }
    // 6.3.0 이후 추가된 콜백
    @Override
    public void onRetryAttemptFinished(String url) {
        
    }
}
```
# 3. API 정보
**1)사용가능한 요청 타입**<br>
-get<br>
-post<br>
-delete<br>
-put<br>
<br>
**2) Method 정보**
### 1. public void requireStringData(int method, final String url)<br>
###   public void requireStringData(int method, final String url, final Map<String, String> params)<br>
### public void requireStringData(final int method, final String url, final Map<String, String> params, final int retryCount)<br>
 - response 값이 string인 url에 요청하는 메소드이다. json값을 callback의 result값으로 받고자 하기 위해 구현했다.<br>
 파라미터가 필요한 경우 Map<String,String> 형식으로 값을 넣으면 된다.
### 2. public void requireEuckrStringData(int method, final String url, final Map<String,String> params)<br>
### public void requireEuckrStringData(final int method, final String url, final Map<String,String> params, final int retryCount)<br>
 - 통신하는 서버의 Charset이 EUC-KR인 경우에는 이 메소드를 사용하며, 로직은 위의 메소드와 동일하다.<br>
### 3. public void require(Request request)<br>
 - string값이 아닌 다른 종류의 Request를 할 때 사용하는 general한 메소드다. 추가로 이 클래스가 확장되면 사용할 일이 없을 것이다.<br>
### 4. public void setOnNetworkResponseListener(OnNetworkResponseListener listener)<br>
 - 위의 메소드들로 통신시 response를 받기 위한 callback을 설정하는 메소드이다.<br>
### 5. public void cancelRetry()<br>
 - 네트워킹 에러 발생시 수행되는 통신 재시도를 멈추게하는 메소드.
### 6.  public void setRetryInterval(long millis)
 - 네트워킹 에러 발생시 수행되는 통신 재시도를 몇 ms간격으로 수행하는 지 설정하는 메소드. default = 1500ms