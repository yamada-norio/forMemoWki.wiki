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

#### v, actionId, eventのそれぞれの意味を教えてください。

OnEditorActionListenerのonEditorActionメソッドには3つの引数があります。

v: このリスナーが設定されたViewです。この場合は、EditTextのインスタンスが渡されます。
actionId: 物理キーボードのEnterキーが押されたときに、IMEが割り当てるアクションのIDです。この値は、EditorInfoクラスに定義されている定数です。IME_ACTION_SEARCHやIME_ACTION_DONEなどがあります。
event: キーが押されたときのKeyEventオブジェクトです。このオブジェクトには、キーが押されたときの詳細な情報が含まれます。
OnEditorActionListenerのonEditorActionメソッドでは、この3つの引数を使用して、物理キーボードのEnterキーが押されたかどうかを判定します。


#### 二次元配列

fun main() {

    val input1 = "a,b,c,d,e,f"
    val input2 = "A,B,C,D,E,F"
    val input3 = "1,2,3,4,5,6"
    
    val array1 = input1.split(",").map { it.toString() }
	val array2 = input2.split(",")
	val array3 = input3.split(",")
    
    
    val matrix = arrayOf(array1, array2,array3)
    val column = 0
    
    val sb = StringBuilder()    
    
for (i in 0 until matrix.size) {
    val matrix2 = (matrix[i][column])

    sb.append(matrix2)
    sb.append(",")
    println(sb)
     
}

	

}


### ３秒遅れて実行

Android StudioでKotlinでコードを実行し、実行されてから3秒後に遅れて実行するには、次のようにします。

```kotlin
import android.os.Handler

fun main() {
    // 3秒後に実行する処理を定義する
    val runnable = Runnable {
        println("3秒後に実行されます")
    }

    // 3秒後にrunnableを実行するように指定する
    val handler = Handler()
    handler.postDelayed(runnable, 3000)
}
```
上記のコードでは、3秒後に実行する処理をRunnableオブジェクトとして定義しています。次に、HandlerクラスのpostDelayedメソッドを使用して、3秒後にrunnableを実行するように指定しています。

注: Android Studioで上記のコードを実行するには、Androidアプリケーションのアクティビティ内で実行する必要があります。アクティビティ内でmain関数を呼び出すことはできませんので、別の関数を呼び出すようにしてください。


### ボタンではなく画面のどこかをタッチしたら実行されるリスナーはありませんか？(Viewのどこかをタッチしたら発動)

画面全体をタッチしたときの動作を実装するには、ActivityクラスやFragmentクラスに定義されているsetContentViewメソッドで表示するレイアウトのルートビューにOnTouchListenerを設定することで実現できます。OnTouchListenerは、Viewクラスに定義されているインターフェースで、単一のonTouchメソッドを定義しています。このメソッドは、画面をタッチしたときに呼び出されます。以下は、画面をタッチしたときにテキストを表示するサンプルコードです。

```kotlin
// レイアウトのルートビューを取得
val rootView = findViewById<ConstraintLayout>(R.id.root_view)

// レイアウトのルートビューにOnTouchListenerを設定
rootView.setOnTouchListener { view, motionEvent ->
    // 画面をタッチしたときの処理
    textView.text = "タッチされました"
    true
}

```
上記のコードでは、rootViewという名前のConstraintLayoutクラスのインスタンスに、setOnTouchListenerメソッドを使用してOnTouchListenerを設定しています。setOnTouchListenerメソッドの引数には、ラムダ式を指定しています。このラムダ式内では、画面をタッチしたときの処理を記述します。

上記のコードでは、画面をタッチすると、textViewという名前のTextViewクラスのインスタンスのテキストを「タッチされました」に更新しています。

注意: OnTouchListenerのonTouchメソッドは、画面をタッチしたときに一度だけ呼び出されます。画面をタッチしたままにすると、それ以降は呼び出されません。また、onTouchメソッド内では、画面のタッチ状態を取得することができます。詳細は、Android公式ドキュメントの「MotionEvent」を参照して


### Kotlinで空の配列を宣言して後から値を配列に追加する方法を教えてください。

Kotlinで空の配列を宣言するには、次のように書きます。

```kotlin
val emptyArray: Array<Int> = arrayOf()
```

このように宣言することで、emptyArrayという名前の、型がIntの配列が生成されます。
次に、値を配列に追加するには、次のように書きます。

```kotlin
emptyArray += 1
emptyArray += 2
emptyArray += 3
```

このようにすることで、配列に1、2、3が順に追加されます。
また、配列に一括で値を追加することもできます。

```kotlin
emptyArray += arrayOf(4, 5, 6)
```

このようにすることで、配列に4、5、6が順に追加されます。

注意: 配列に値を追加することを「配列を変更する」と言います。Kotlinでは、変更できる配列を「可変配列」、変更できない配列を「不変配列」と呼びます。上記の例では、emptyArrayが可変配列であることを示すために、valを使用しています。もし、不変配列を使用したい場合は、次のように宣言します。

```kotlin
val emptyArray: Array<Int> = arrayOf()
```

不変配列は、値を追加することができません。代わりに、新しい配列を生成して、その配列に値を追加することができます。


```
val newArray = emptyArray + 1
```

このようにすることで、newArrayという名前の、emptyArrayに1が追加された新しい配列が生成されます。

#### 配列は文字列型です。

```kotlin
val stringArray: Array<String> = arrayOf()
```


このように宣言することで、stringArrayという名前の、型がStringの配列が生成されます。
次に、値を配列に追加するには、次のように書きます

```kotlin
stringArray += "hello"
stringArray += "world"
```

このようにすることで、配列に"hello"、"world"が順に追加されます。
また、配列に一括で値を追加することもできます


```kotlin
stringArray += arrayOf("kotlin", "is", "awesome")
```

このようにすることで、配列に"kotlin"、"is"、"awesome"が順に追加されます。
注意: 配列に値を追加することを「配列を変更する」と言います。Kotlinでは、変更できる配列を「可変配列」、変更できない配列を「不変配列」と呼びます。上記の例では、stringArrayが可変配列であることを示すために、valを使用しています。もし、不変配列を使用したい場合は、次のように宣言します。


```kotlin
val stringArray: Array<String> = arrayOf()
```

不変配列は、値を追加することができません。代わりに、新しい配列を生成して、その配列に値を追加することができます。

```kotlin
val newArray = stringArray + "kotlin"
このようにすることで、newArrayという名前の、stringArrayに"kotlin"が追加された新しい配列が生成されます。
```


配列に追加したい値は変数を使いたいです。
Kotlinで変数を使って、配列に値を追加するには、次のように書きます。

```kotlin
val value = "kotlin"
stringArray += value
```
このようにすることで、配列に変数valueに代入されている値"kotlin"が追加されます。

また、複数の変数を使って、配列に値を追加することもできます。

```kotlin
val value1 = "hello"
val value2 = "world"
stringArray += value1
stringArray += value2
```
このようにすることで、配列に変数value1に代入されている値"hello"、変数value2に代入されている値"world"が順に追加されます。

注意: 配列に値を追加することを「配列を変更する」と言います。Kotlinでは、変更できる配列を「可変配列」、変更できない配列を「不変配列」と呼びます。上記の例では、stringArrayが可変配列であることを示すために、valを使用しています。もし、不変配列を使用したい場合は、次のように宣言します。

```kotlin
val stringArray: Array<String> = arrayOf()
```
不変配列は、値を追加することができません。代わりに、新しい配列を生成して、その配列に値を追加することができます。


```kotlin
val value = "kotlin"
val newArray = stringArray + value
```
このようにすることで、newArrayという名前の、stringArrayに変数valueに代入されている値"kotlin"が追加された新しい配列が生成されます。












