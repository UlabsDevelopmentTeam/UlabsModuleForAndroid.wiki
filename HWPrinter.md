# HWPrinter 소개
 - 이 모듈은 Ulabs에서 주로 사용하는 HP-083 프린터와 단말기를 USB로 연결시 상호작용 할 수 있게 하는 모듈이다.
 - 이 모듈은 프린터 기기의 제약사항으로 인해 유의 해야 할 사항이 많다. 개발시 주의사항을 반드시 명심하자!
 - 이 모듈은 두가지 패키지로 나누어져 있으며 내용은 다음과 같다.
     * util : 프린트 작업을 수행하기 위한 class 및 프린터의 USB권한을 획득하기 위한 class
     * view : 프린트를 할 내용을 customizing하기 위해 사용하는 custom view class들이 존재
 - 프린팅을 하기 위해서 구현해야하는 순서는 다음과 같다.<br>
   1) USB연결 허가 로직<br>
   2) 프린팅 되는 layout 생성<br>
   3) layout의 내용을 Bitmap객체로 변환<br>
   4) Bitmap 객체를 이용하여 프린팅 API 호출<br>

## 사전 준비 : request USB Permission
 - 이 모듈을 지원하는 프린터는 USB로 단말기와 연결해야 하며, 단말기와 연결시 반드시 연결 허가를 사용자에게서 받아야 한다. 그러므로 이 모듈을 사용하기 위해서는 허가를 요청할 수 있도록 구현해 놓아야 한다. 
 - 허가를 요청 하기 위해 필자는 두 가지 방법을 소개한다.
    * 빈 액티비티를 이용한 request 방법. -> USB로 연결시 사용자에게 바로 허가 요청을 하므로 가장 direct한 방식.
    * 모듈 내부에 있는 HWPrintUsbReceiver 를 이용한 방법. -> 프린터 사용이 필요한 시점에서 허가 요청을 받도록 구현 가능.
### 1) 빈 액티비티를 이용한 request USB Permission
 - 우선 빈 Activity를 만든다. 그 다음 Manifest에서 다음과 같이 등록해준다.
<pre><code>
&lt;activity android:name=".TestActivity3"&gt;                                                                             
    &lt;intent-filter&gt;                                                                                                  
        &lt;action android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED"/&gt;                                     
    &lt;/intent-filter&gt;                                                                                                 
    &lt;meta-data android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED" android:resource="@xml/device_filter"/&gt;
&lt;/activity&gt;                                                                                                          
</code></pre>
 - 여기서 device_filter는 모듈 내부에서 정의되어 있는 리소스이다.
 - 빈 액티비티에서는 다음과 같이 구현한다.
<pre><code>
public class TestActivity3 extends Activity {
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        showToastAndFinish("HW-083 프린터가 연결되었습니다.");
    }

    private void showToastAndFinish(String msg){
        Toast.makeText(this, msg, Toast.LENGTH_LONG).show();
        finish();
    }
}
</code></pre>
 - 이렇게 구현하면 USB 연결 시 바로 permission을 요청하며 요청 허가시 빈 액티비티가 실행되고 토스트를 던진 다음 빈 액티비티는 종료되게 된다.
### 2) HWPrintUsbReceiver를 이용한 권한 요청
 - 이 방법은 모듈에 정의되어 있는 BR인 HWPrintUsbReceiver class를 동적으로 등록하고, 이 리시버에 요청시 호출되는 콜백 메소드를 이용하여 권한을 요청한다. 다음과 같이 리시버와 콜백을 등록하고 이를 Broadcasting하기 위해 이용할 PendingIntent를 만든다.
<pre><code>
HWPrintUsbReceiver receiver = new HWPrintUsbReceiver();                                                          
receiver.setOnUSBPermissionCallback(new OnUSBPermissionCallback() {                                              
    @Override                                                                                                    
    public void onPermissionGranted() {
        //callback 호출시 행동, 이 로직은 프린트 로직                                                                          
        layout_print.buildDrawingCache();                                                                        
        Bitmap printedBitmap = layout_print.getDrawingCache();                                                   
                                                                                                                 
        if(printedBitmap != null){                                                                               
            HWBitmapPrinting.generate(TestActivity2.this, printedBitmap, HWBitmapPrinting.ALIGN_RIGHT, 550, 480);
        }                                                                                                        
    }                                                                                                            
});                                                                                                              
permissionIntent = PendingIntent.getBroadcast(this,0, new Intent(HWPrintUsbReceiver.ACTION_USB_PERMISSION), 0);  
IntentFilter filter = new IntentFilter(HWPrintUsbReceiver.ACTION_USB_PERMISSION);                                
registerReceiver(receiver, filter);                                                                              
</code></pre>
 - 그 다음 Permission을 요청해야하는 시점에 아래 로직을 호출한다.
<pre><code>
HWPrintDriver printDriver = new HWPrintDriver(this);
printDriver.requestPermission(permissionIntent);    
</code></pre>
만약 최초 click시 퍼미션을 요청하고자 한다면 onClick()에서 위의 로직을 호출하면 된다. 
## 1. Printing 되는 layout 구성
 - 이 모듈을 사용하여 프린팅 하기 위해서는 가장 먼저 프린팅의 대상이 되는 Bitmap 객체를 만드는 것이다.
 - 이를 만들기 위해서는 우선 Bitmap 객체가 될 레이아웃을 미리 구성해야 한다. 그런데 프린터의 제약사항 때문에 기존에 안드로이드에서 제공하는 Widget들은 사용할 수 없다. 그러므로 view 패키지에 있는 커스텀뷰들을 활용하여 레이아웃을 구성해야 한다.
 - 모듈에서 현재 제공하는 뷰 들은 다음과 같다. 자세한 내용은 뒤에서 소개한다.
     * HWPrintTextView - TextView와 같은 역할
     * HWPrintLineView - 가로 줄을 그릴 때 사용
     * HWBarcodeView - 바코드를 생성할 때 사용
     * HWQRCodeView - QRCode를 생성할 때 사용

### Layout 구성시 유의 사항
1. 레이아웃의 background속성을 반드시 White(#ffffff)로 지정해야 한다.
2. 레이아웃이 들어가는 최상단 부모에 xmlns:app="http://schemas.android.com/apk/res-auto" 를 추가한다.
3. 레이아웃의 width, height는 px 값으로 설정해야 하며, 특히 height값은 480px를 넘지 않는 것을 권장한다. 왜냐하면 프린트되는 종이의 사이즈 때문이며, 종이 사이즈를 넘어가게되면 비정상적으로 출력된다.
4. 기존의 margin, padding, gravity, weight 속성은 경우에 따라서 사용해도 된다. 다만 Preview에서 이상하게 출력되거나 의도치 않는 결과가 나올 가능성이 있다.
5. AndroidStudio의 버그로 인해 뷰의 내용이 지정한 px영역을 넘어가는 경우가 있다. 그러나 출력물은 의도된 대로 나올 것이다. 그러므로 
이상하게 나와도 당황하지말자!
### Custom View 소개
### HWPrintTextView
 - 기본적인 TextView역할을 한다.
 - 속성
    * app:text => 입력될 텍스트를 설정한다.
    * app:textSize => 텍스트의 size를 설정한다. <px단위>, default = 50px
    * app:textAlign => 텍스트의 정렬을 설정한다. <"center","left","right"> 중 하나로 설정한다. default = "center"
    * app:textStyle => 텍스트의 Style을 설정한다 <"normal","bold"> 중 하나로 설정한다. default = "normal"
    * app:textColorMode => 텍스트의 색상을 설정한다. 프린터 제약으로 인해 <"white","black"> 중 하나로 설정해야 한다. "black"이 기본값이다.
    * app:textSizeMeasureViewHeight => 텍스트의 size가 설정값과 관계없이 View의 height값을 따라가도록 하는 설정이다 boolean값이며, 기본값은 false이다.
### HWLineView
 - 가로줄을 그리는데 사용되는 단순한 뷰이다.
 - 속성
    * app:Linethickness => 줄의 두께를 설정한다. 정수를 입력하며 단위는 px이다. default = "1"
### HWBarcodeView
 - 바코드를 그리는데 사용되는 뷰이다.
 - 속성
    * app:code => 바코드로 표시될 string값을 설정한다. 이 값을 설정하지 않으면 아무것도 나오지 않는다.
    * app:barcodeWidth => 바코드의 넓이를 설정한다. <px단위> default = 100px
    * app:barcodeHeight => 바코드의 높이를 설정한다. <px단위> default = 50px
### HWQRCodeView
 - QRCode를 그리는데 사용되는 뷰이다. QRCode의 크기는 뷰의 사이즈와 동일하다.
 - 속성
    * app:qr_code_data => QRCode로 만들어질 데이터를 설정한다.
### 예시
<pre><code>
&lt;LinearLayout                                                        
    android:id="@+id/layout_print"                                   
    android:layout_width="550px"                                     
    android:layout_height="480px"                                    
    android:orientation="vertical"                                   
    android:background="#ffffff"                                     
    &gt;                                                                
                                                                     
    &lt;LinearLayout                                                    
        android:layout_width="match_parent"                          
        android:layout_height="wrap_content"                         
        android:orientation="vertical"                               
        android:background="#ffffff"                                 
        android:paddingTop="10px"                                    
        android:paddingBottom="50px"                                 
        &gt;                                                            
        &lt;LinearLayout                                                
            android:layout_width="match_parent"                      
            android:layout_height="wrap_content"                     
            android:orientation="vertical"                           
            &gt;                                                        
            &lt;LinearLayout                                            
                android:layout_width="match_parent"                  
                android:layout_height="wrap_content"                 
                android:orientation="vertical"                       
                &gt;                                                    
                &lt;com.ulabs.ulabsmodule.hwprinter.view.HWPrintTextView
                    android:id="@+id/print_text_title"               
                    android:layout_width="match_parent"              
                    android:layout_height="wrap_content"             
                    android:background="#ffffff"                     
                    app:text="교육 제목\n???"                            
                    app:textSize="40"                                
                    app:textAlign="center"                           
                    /&gt;                                               
                &lt;com.ulabs.ulabsmodule.hwprinter.view.HWPrintTextView
                    android:id="@+id/print_text_title2"              
                    android:layout_width="match_parent"              
                    android:layout_height="wrap_content"             
                    android:background="#ffffff"                     
                    app:text="교육 부제목"                                
                    app:textSize="40"                                
                    app:textAlign="center"                           
                    /&gt;                                               
            &lt;/LinearLayout&gt;                                          
        &lt;/LinearLayout&gt;                                              
                                                                     
        &lt;com.ulabs.ulabsmodule.hwprinter.view.HWPrintLineView        
            android:layout_width="match_parent"                      
            android:layout_height="wrap_content"                     
            /&gt;                                                       
    &lt;/LinearLayout&gt;                                                  
                                                                     
                                                                     
    &lt;com.ulabs.ulabsmodule.hwprinter.view.HWPrintTextView            
        android:id="@+id/print_text_name"                            
        android:layout_width="match_parent"                          
        android:layout_height="wrap_content"                         
        android:background="#ffffff"                                 
        app:text="유 랩 스"                                             
        app:textSize="140"                                           
        app:textAlign="center"                                       
        app:textStyle="bold"                                         
        /&gt;                                                           
    &lt;com.ulabs.ulabsmodule.hwprinter.view.HWPrintTextView            
        android:id="@+id/print_text_area"                            
        android:layout_width="match_parent"                          
        android:layout_height="wrap_content"                         
        android:background="#ffffff"                                 
        app:text="소속"                                                
        app:textSize="35"                                            
        app:textAlign="center"                                       
        app:textColorMode="black"                                    
        /&gt;                                                           
    &lt;LinearLayout                                                    
        android:layout_width="match_parent"                          
        android:layout_height="wrap_content"                         
        android:gravity="center"                                     
        android:layout_marginTop="10px"                              
        &gt;                                                            
        &lt;com.ulabs.ulabsmodule.hwprinter.view.HWBarcodeView          
            android:id="@+id/print_barcode"                          
            android:layout_width="wrap_content"                      
            android:layout_height="wrap_content"                     
            app:code="12345678"                                      
            app:barcodeWidth="400"                                   
            app:barcodeHeight="60"                                   
            /&gt;                                                       
    &lt;/LinearLayout&gt;                                                  
                                                                     
    &lt;LinearLayout                                                    
        android:layout_marginTop="15px"                              
        android:layout_width="match_parent"                          
        android:layout_height="60px"                                 
        android:background="#000000"                                 
        android:gravity="center"                                     
        &gt;                                                            
        &lt;com.ulabs.ulabsmodule.hwprinter.view.HWPrintTextView        
            android:id="@+id/print_subject"                          
            android:layout_width="match_parent"                      
            android:layout_height="wrap_content"                     
            app:textColorMode="white"                                
            app:text="주관 : 주관사"                                      
            app:textSize="25"                                        
            app:textStyle="bold"                                     
            /&gt;                                                       
                                                                     
    &lt;/LinearLayout&gt;                                                  
&lt;/LinearLayout&gt;                                                      
</code></pre>
## 2. 만든 레이아웃을 Bitmap 객체로 만들기
 - 이 과정은 절대로 복잡하지 않다. Layout을 findViewById()를 이용하여 Layout객체를 만들고 다음과 같이 구현하면 된다.
<pre><code>
layout_print = findViewById(R.id.layout_print);

layout_print.buildDrawingCache();                     
Bitmap printedBitmap = layout_print.getDrawingCache();
</code></pre>
 - 유의할 점 => 이 로직은 onCreate()에서는 구현해서는 안된다. 레이아웃이 그려지는 시점이기 때문에 Bitmap객체가 null이다.
## 3. 만든 Bitmap 객체를 이용하여 출력
 - 이 과정도 다음과 같이 단순히 API를 호출하면 끝난다.
<pre><code>
if(printedBitmap != null){                                                                 
    HWBitmapPrinting.generate(this, printedBitmap, HWBitmapPrinting.ALIGN_RIGHT, 550, 480);
}                
</code></pre>
### HWBitmapPrinting.generate(context, bitmap, align, width, height) API
 - 출력을 하기 위해서 반드시 호출해야하는 API이다.
 - 세 번째 인자는 HWBitmapPrinting.ALIGN_LEFT, HWBitmapPrinting.ALIGN_RIGHT, HWBitmapPrinting.ALIGN_CENTER 중 하나가 들어간다.
 - width, height는 int형 이며 px단위이다.
 - generate(context, bitmap)을 호출 할 수도 있다. 이를 호출하면 align은 center, width와 height는 각각 550, 480으로 맞춰진다. 
 - USB Permission 도 허가를 받았고, USB연결이 이상하지 않으며(기기불량, 연결 젠더 불량 등...), 연결된 프린터 기기가 HW-083기종이라면 문제없이 출력될 것이다.
 