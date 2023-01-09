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

Add ViewModel and LiveData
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