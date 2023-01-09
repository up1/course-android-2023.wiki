# Workshop with Demo App
* Use Kotlin
* Android Architecture
  * View and Data binding
  * ViewModel
  * LiveData
  * Repository
    * Local data with Room
    * Remote data with Retrofit and OkHTTP
* Testing

## Step 1 :: Create project with Login Activity
* View binding
* ViewModel

Enabled view binding in file `build.gradle`
```
buildFeatures {
        viewBinding true
}
```

Add dependencies of ViewModel and LiveData
```
dependencies {

    implementation 'androidx.core:core-ktx:1.7.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    implementation 'androidx.lifecycle:lifecycle-livedata-ktx:2.5.1'
    implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.5.1'
}
```

LoginActivity :: View Binding and ViewModel
```
class LoginActivity : AppCompatActivity() {

    private lateinit var loginViewModel: LoginViewModel
    private lateinit var binding: ActivityLoginBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityLoginBinding.inflate(layoutInflater)
        setContentView(binding.root)

        val username = binding.username
        val password = binding.password
        val login = binding.login
        val loading = binding.loading

        loginViewModel = ViewModelProvider(this, LoginViewModelFactory())
            .get(LoginViewModel::class.java)
    }
}
```

## Step 2 :: Add Remote Datasource with Retrofit and OkHttp

Add dependencies of Retrofit and OkHttp
```
dependencies {
    implementation 'com.google.code.gson:gson:2.9.0'
    implementation 'com.squareup.retrofit2:retrofit:2.9.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
    implementation 'com.squareup.okhttp3:logging-interceptor:5.0.0-alpha.1'
}
```

Example API 
* https://www.appsloveworld.com/sample-rest-api-url-for-testing-with-authentication#huserlogin

Enable NETWORK and use HTTP (Clear text)!! in file AndroidManifest.xml
```
<uses-permission android:name="android.permission.INTERNET" />

<application
        android:usesCleartextTraffic="true"
...
```



## Step 3 :: Blocking code vs Non-Blocking
* Working with [Kotlin coroutine](https://kotlinlang.org/docs/coroutines-overview.html)
* [Kotlin coroutines on Android](https://developer.android.com/kotlin/coroutines)


Add dependency in file build.gradle
```
dependencies {
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.3.9'
}
```

Execute in background thread
```
class LoginViewModel(
    private val loginRepository: LoginRepository
): ViewModel() {

    fun login(username: String, token: String) {
        // Create a new coroutine to move the execution off the UI thread
        viewModelScope.launch(Dispatchers.IO) {
            val jsonBody = "{ username: \"$username\", token: \"$token\"}"
            loginRepository.makeLoginRequest(jsonBody)
        }
    }
}
```


