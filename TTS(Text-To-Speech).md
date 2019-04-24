# TTS(Text to Speech)
 - TTS는 영어 뜻 그대로 텍스트를 읽어서 음성으로 내보내는 역할을 하는 것이다. 안드로이드에서는 기본적으로 google tts를 제공하고 있으며, 삼성 모바일을 사용하는 경우 모바일에 삼성 tts가 기본으로 설치되어 있음을 확인 할 수 있다.
 - Android 에서는 이 tts 앱을 다룰 수 있는 API가 존재하는데, 그 것은 바로 TextToSpeech class 이다. 이 클래스를 활용한 로직을 직접 매니져 클래스를 싱글톤으로 고안하여 모듈화시켰다. 이 문서는 매니져 클래스의 사용법을 나타낸다.

# 사용법
 - 소개글에서도 봤듯이 매니져클래스는 싱글톤으로 구현했으며, 이름은 TTSManager class이다. 이를 다음과 같이 선언한다.
<pre><code>
    ttsManager = TTSManager.getManager(context);
</code></pre>
 - 이 때 유의해야 할 점은 위의 로직으로 매니져를 호출하고 나서 바로 speck()등의 api를 사용하면 작동하지 않는다. 왜냐하면, 생성자에서 TextToSpeech 객체를 생성할 때 OninitListener가 정의되는데, 이 리스너에 의한 callback이 실행되어야 비로소 TextToSpeech 객체를 사용할 수 있는지 아닌지의 여부가 결정되기 때문이다. 그러므로 TTSManager.getManager(context).speck() 형태의 호출은 피해야 한다.
 - 위의 경우를 피하기 위해서는 초기화 로직이 실행되는 부분에 위의 소스코드처럼 매니져 클래스를 정의하고, click, touch 같은 이벤트 콜백에서 speck() 등의 api를 호출하자.

# API 소개
## void speck(String text, float pitch, float speed, int queueMode)
 - 이 api를 호출하면 text의 음성을 pitch, speed, queueMode 설정에 맞게 발생시킨다.
 - 첫 번째 인자에 읽을 text를 넣는다. 
 - 두 번째 인자는 음성의 높낮이를 설정한다. (1.0f 기준)
 - 세 번째 인자는 음성의 속도를 설정한다. (1.0f 기준)
 - 네번째의 queueMode는 다음과 같은 Constant 값을 가진다.
1. QUEUE_MODE_FLUSH -> 이 값을 설정하면 음성이 나오는 도중에 새로운 음성을 발생시킬 때 나오던 음성은 사라지고 새로운 음성이 시작된다. 이 값을 설정하면 반응속도가 빠르지만 중간에 나오다가 사운드가 끊기게 되어 의미전달이 안될 가능성을 내포하고 있다.<br>
2. QUEUE_MODE_ADD -> 이 값을 설정하면 음성이 queue Stack에 쌓여서 끊어지지 않고 순서대로 음성이 발생된다. 이 값을 설정하면, 음성이 짤리는 일은 절대 없다. 그러나 반응속도가 QUEUE_MODE_FLUSH보다 현저히 느림을 알 수 있으며, 상황에 따라 앱의 성능이 좋지 않은 것 같다고 오해를 받을 가능성을 내포하고 있다.<br>
 - 예시
<pre><code>
    ttsManager.speck("안녕하세요", 1.0f, 1.0f, TTSManager.QUEUE_MODE_FLUSH);
</code></pre>
## void changeLanguageLocale(Locale locale)
 - 이 API를 호출하면 tts의 Language Locale 설정을 변경할 수 있게 해준다.
<pre><code>
     ttsManager.changeLanguageLocale(Locale.KOREAN);
</code></pre>
## void shutDown()
 - 이 api를 사용하면 매니져 클래스 내부의 TextToSpeech 객체를 가비지 컬렉션 할 수 있게 된다. 메모리 관리를 위해 onDestroy() 같은 종료되는 로직이 호출되는 곳에 꼭 호출해주자
 - 예시
<pre><code>
 protected void onDestroy(){
    ttsManager.shutDown();
 }
</code></pre>