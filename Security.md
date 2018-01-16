# Security Module
 - Text를 'AES' 형식과 'SHA-256' 형식으로 암호화 하는 API를 담고 있다.
## AES 방식으로 text를 암호, 복호화 호출
 - 아래의 예시의 형태로 API를 사용하면 된다.
<pre><code>
String rawText = "Ulabs1";                                                                                  
String securityText = SHA256Generator.generate(rawText);                                                    
                                                                                                            
Log.d("ljm2006", "Raw : " + rawText + ", Secure : " + securityText);                                        
                                                                                                            
String plainText = "Ulabs1";                                                                                
ByteArrayOutputStream cipherText = new ByteArrayOutputStream();                                             
ByteArrayOutputStream decryptResult = new ByteArrayOutputStream();                                          
                                                                                                            
try {                                                                                                       
    AESEncryptor.encrypt(plainText.getBytes("UTF-8"), cipherText);//암호화                                          
    AESEncryptor.decrypt(cipherText.toByteArray(), decryptResult);//복호화                                          
                                                                                                            
    Log.i("ljm2006", "AES Raw : " + plainText + " Encrypt : " + cipherText + " Decrypt : " + decryptResult);
} catch (UnsupportedEncodingException e) {                                                                  
    e.printStackTrace();                                                                                    
}                                                                                                           
</code></pre><br>
로그의 결과는 다음과 같다.
<pre><code>
    AES Raw : Ulabs1 Encrypt : Ĺ��ڼ��\�JpY Decrypt : Ulabs1
</code></pre>
## 'SHA-256' 방식으로 암호화
 - SHA 방식의 암호화는 복호화 로직은 현재 존재하지 않는다. (복호화 하기 어렵다.)
 - 아래의 예시로 API를 사용하면 된다.
<pre><code>
String rawText = "Ulabs1";
String securityText = SHA256Generator.generate(rawText);
Log.d("ljm2006", "Raw : " + rawText + ", Secure : " + securityText);
</code></pre><br>
로그의 결과는 다음과 같다.
<pre><code>
Raw : Ulabs1, Secure : a5598b6b194190d070ec099da3f70ca0ce5870d387f1c783afb0ab38167bb28a
</code></pre>
