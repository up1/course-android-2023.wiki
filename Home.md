# List of workshops and code snippets

### Android Manifest file
```
<manifest>

    <uses-permission android:name="android.permission.INTERNET" />

    <application>
        <activity
            android:name=".MainActivity"
            android:permission="com.google.socialapp.permission.SHARE_POST"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

            <meta-data
                android:name="android.app.lib_name"
                android:value="" />
        </activity>
    </application>

</manifest>
```

### Android security :: Can't snapshot and don't show background app
```
import android.os.Bundle
import android.view.WindowManager.LayoutParams
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        window.setFlags(
            LayoutParams.FLAG_SECURE,
            LayoutParams.FLAG_SECURE)
    }
}
```

### Working with element in layout and Listener

Example with Button
```
class MainActivity : AppCompatActivity() {

    private lateinit var myButton: Button

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        myButton = findViewById(R.id.my_button)
        myButton.setOnClickListener(object : View.OnClickListener {
            override fun onClick(view: View) {
                println("onClick")
            }
        })
    }
}
```

### Working with [Data Binding Library](https://developer.android.com/topic/libraries/data-binding)

Step 1 :: Enable dataBinding in file `build.gradle`
```
android {
    buildFeatures {
        dataBinding true
    }
}
```

TODO
