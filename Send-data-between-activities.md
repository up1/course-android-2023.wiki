# Send data between activities
* Intent
* ViewModel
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

## 2. Shared preferences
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

## 3. Singleton

Create class
```
object MySingleton {
    var data: String? = null
}
```

Use
```
MySingleton.data = "This is some data"
```