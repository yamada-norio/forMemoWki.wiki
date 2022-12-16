# kotlin

### 音を鳴らす
#### Class定義

```kotlin
class SoundPlayer {
    private var mediaPlayer: MediaPlayer? = null

    fun play(context: Context, resourceId: Int) {
        mediaPlayer?.release()
        mediaPlayer = MediaPlayer.create(context, resourceId)
        mediaPlayer?.start()
    }

//    fun stop() {
//        mediaPlayer?.release()
//        mediaPlayer = null


}

```

#### インスタンス化
```Kotlin
val soundPlayer = SoundPlayer()
soundPlayer.play(this, R.raw.seikai)
```


### フォーカス外れたら起動するリスナ
```Kotlin
        inputTextLower.setOnFocusChangeListener { _, hasFocus ->

            when (hasFocus) {
                true -> {
                }
                false -> {
                }
```

### sharedPreferences 基本的な使い方

```Kotlin
        //メソッド呼び出し
        val sharedPreferences = getSharedPreferences("my_prefs", Context.MODE_PRIVATE)

        //設定値書き込み
        val editor = sharedPreferences.edit()
        editor.putString("my_setting", "my_value")
        editor.apply()

        //値の呼び出し
        val mySetting = sharedPreferences.getString("my_setting", "default_value")

```


Androidで画面をスワイプしてSubActivityを呼び出すClassの例を以下に示します。このコードでは、引数で指定された距離以上、画面を上にスワイプするとSubActivityが呼び出されます。言語はKotlinです。

```Kotlin
class MainActivity : AppCompatActivity() {
    // スワイプする距離
    private var swipeDistance = 100

    // SubActivityを呼び出すためのIntent
    private val subActivityIntent = Intent(this, SubActivity::class.java)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // 画面をスワイプしたときの処理
        main_layout.setOnTouchListener { _, event ->
            // 画面を上にスワイプしたかどうかを判定する
            if (event.action == MotionEvent.ACTION_UP && event.rawY < swipeDistance) {
                // SubActivityを呼び出す
                startActivity(subActivityIntent)
            }
            return@setOnTouchListener true
        }
    }

    // スワイプする距離を設定する関数
    fun setSwipeDistance(distance: Int) {
        swipeDistance = distance
    }
}
```

### 親Classから継承する
```kotlin
// MainActivityの中で、ImageViewを宣言します。
class MainActivity : AppCompatActivity() {
  lateinit var imageView: ImageView

  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)

    // setContentViewが呼び出された後に、findViewByIdを実行します。
    imageView = findViewById(R.id.topImage)
  }
}

// MyClassとMySubActivityの中で、ImageViewを使用します。
class MyClass {
  fun func1(activity: MainActivity) {
    // ImageViewを使用します。
    activity.imageView.setImageResource(R.drawable.image1)
  }

  fun func2(activity: MainActivity) {
    // ImageViewを使用します。
    activity.imageView.setImageResource(R.drawable.image2)
  }
}

class MySubActivity : Activity() {
  fun func1(activity: MainActivity) {
    // ImageViewを使用します。
    activity.imageView.setImageResource(R.drawable.image1)
  }

  fun func2(activity: MainActivity) {
    // ImageViewを使用します。
    activity.imageView.setImageResource(R.drawable.image2)
  }
}
```

### 別のActivityを開く
```kotlin
val subActivityIntent = Intent(this, SubActivity::class.java)
startActivity(subActivityIntent)
```



### AndroidでのEditTextで物理キーボードのEnterキーが押されたことを検出する方法を教えてください。言語はKotlinです。

EditTextで物理キーボードのEnterキーが押されたことを検出するには、EditTextにOnEditorActionListenerを設定し、
onEditorActionメソッド内でEnterキーが押されたかどうかを判定します。

以下は、EditTextを使用してEnterキーが押されたことを検出する方法の例です。

```Kotlin
// EditTextを作成します
val editText = EditText(context)

// OnEditorActionListenerを設定します
editText.setOnEditorActionListener { v, actionId, event ->
    // Enterキーが押されたかどうかを判定します
    if (actionId == EditorInfo.IME_ACTION_SEARCH ||
        actionId == EditorInfo.IME_ACTION_DONE ||
        event != null &&
        event.action == KeyEvent.ACTION_DOWN &&
        event.keyCode == KeyEvent.KEYCODE_ENTER) {

        // Enterキーが押されたときの処理をここに記述します
        return@setOnEditorActionListener true
    }
    false
}
```

上記の例では、onEditorActionメソッドでは、Enterキーが押されたかどうかを3つの方法で判定しています。

actionIdがIME_ACTION_SEARCHまたはIME_ACTION_DONEの場合
eventがnullではなく、event.actionがKeyEvent.ACTION_DOWNであり、event.keyCodeがKeyEvent.KEYCODE_ENTERの場合
上記のいずれも当てはまらない場合、falseを返します。
Enterキーが押されたときの処理は、onEditorActionメソッド内で記述します。上記の例では、Enterキーが押されたときにtrueを返すようにしています。

###v, actionId, eventのそれぞれの意味を教えてください。

OnEditorActionListenerのonEditorActionメソッドには3つの引数があります。

v: このリスナーが設定されたViewです。この場合は、EditTextのインスタンスが渡されます。
actionId: 物理キーボードのEnterキーが押されたときに、IMEが割り当てるアクションのIDです。この値は、EditorInfoクラスに定義されている定数です。IME_ACTION_SEARCHやIME_ACTION_DONEなどがあります。
event: キーが押されたときのKeyEventオブジェクトです。このオブジェクトには、キーが押されたときの詳細な情報が含まれます。
OnEditorActionListenerのonEditorActionメソッドでは、この3つの引数を使用して、物理キーボードのEnterキーが押されたかどうかを判定します。