# Send data between activities
* Intent
* ViewModel
* Shared preferences
* Singleton

## 1. Intent

First Activity
```
val intent = Intent(this, SecondActivity::class.java)
intent.putExtra("my_key", myData.text.toString())
startActivity(intent)
```

Second Activity
```
intent.getStringExtra("my_key")
```

## 2. [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)

First Activity
```
val sharedPreferences = getSharedPreferences("prefs", Context.MODE_PRIVATE)
val editor = sharedPreferences.edit()
editor.putString("my_key", data)
editor.apply()
```

Second Activity
```
val sharedPreferences = getSharedPreferences("prefs", Context.MODE_PRIVATE)
val data = sharedPreferences.getString("my_key", "default value")
```


## 3. Shared preferences


## 4. Singleton