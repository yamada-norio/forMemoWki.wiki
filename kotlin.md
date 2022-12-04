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
