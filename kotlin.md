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
