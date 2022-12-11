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
package com.example.codematchchecker

import android.app.Activity
import android.os.Bundle
import android.widget.ImageView
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    lateinit var imageView: ImageView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // setContentViewが呼び出された後に、findViewByIdを実行します。
        imageView = findViewById(R.id.imageView)

        val myClass = MyClass()
        myClass.func1(this)
    }
}

// MyClassとMySubActivityの中で、ImageViewを使用します。
class MyClass {
    fun func1(activity: MainActivity) {
        // ImageViewを使用します。
        activity.imageView.setImageResource(R.drawable.ok)
    }

    fun func2(activity: MainActivity) {
        // ImageViewを使用します。
        activity.imageView.setImageResource(R.drawable.ng)
    }
}

class MySubActivity : Activity() {
    fun func1(activity: MainActivity) {
        // ImageViewを使用します。
        activity.imageView.setImageResource(R.drawable.ok)
    }

    fun func2(activity: MainActivity) {
        // ImageViewを使用します。
        activity.imageView.setImageResource(R.drawable.ng)
    }
}

```