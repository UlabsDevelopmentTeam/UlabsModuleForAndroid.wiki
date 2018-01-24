# GPSManager
 - GPSManager를 사용하면 단말기의 위치 정보를 알 수 있다.
 - 이 API를 사용하기 위해서는 아래의 권한이 무조건 필요하다.
<pre><code>
&lt;uses-permission android:name="android.permission.INTERNET"/&gt; 
&lt;uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/&gt;  
&lt;uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/&gt;
</code></pre>
 - 여기서 ACCESS_FINE_LOCATION은 위험권한 이므로 API 23이상에서 권한처리를 반드시 해주어야 한다.
## 사용법
 - GPSManager class는 싱글톤으로 구현되어 있다. 그러므로 다음과 같이 사용하면 된다.
<pre><code>
gpsManager = GPSManager.getInstance(context);
</code></pre>
 ### GPSData 얻기, loadGPSData()
 - 아래의 API를 호출하면 된다.
<pre><code>
gpsManager.loadGPSData();
</code></pre>
 - 이 API를 호출하면 위도, 경도 데이터가 들어있는 Location객체를 얻을 수 있다.
 - 만약 단말기가 gps 비활성화 상태라면 이 API를 호출시 설정창으로 이동할 수 있는 alert가 나타난다.
 - 만약 권한 설정이 되어 있지 않은 상태에서 api를 호출하는 경우 아무 작동도 하지 않으며, 경고 Toast가 출력된다.
 - 이 API를 이용하여 위치를 찾을 때는 우선적으로 Network를 사용하도록 구현했다.
### LocationChangeCallback
 - loadGPSData()를 호출하여 위치 데이터 값을 받으면 GPSManager 내부에서 onLocationChanged()를 호출한다. 
 - 이 호출되는 시점에 대한 callback을 정의하여 위치 데이터를 얻고 위젯 등에 적용할 수 있게 된다. 
 - callback 정의 예시
<pre><code>
gpsManager.setOnLocationChangeCallback(new LocationChangeCallback() {    
    @Override                                                            
    public void onLocationChanged(Location location) {                   
        //Location 객체의 getLatitude(), getLongitude() 로 위도, 경도 값을 얻을 수 있다.
    }                                                                    
});                                                                      
</code></pre>
### stopLoadingGPS()
 - loadGPSData()를 호출하면 주기적으로 위치 정보를 받으려고 시도하는데, 이는 배터리 소모를 높이게 되는 원인이 된다. 
 - 이 API를 호출하면 위치 정보 업데이트를 하지 않는다.
 - 예를 들어 하나의 Activity에서만만 gps정보를 받고 다른 액티비티에서는 받는 것을 원하지 않는다면, 받고자 하는 Activity의 onDestroy()에 이 API를 호출하면 된다.
 - 예시 
<pre><code>
@Override                                                                                         
protected void onDestroy() {                                                                      
    super.onDestroy();                                                                            
    gpsManager.stopLoadingGPS();                                                                  
}                                                                                                 
</code></pre>