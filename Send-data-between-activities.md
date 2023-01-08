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



## 2. ViewModel


## 3. Shared preferences


## 4. Singleton