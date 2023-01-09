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

Mapping API with Retrofit
```
interface UserApi {

    @POST("/api/authaccount/login")
    suspend fun loginUser(@Body loginRequest: LoginRequest): Response<LoginResponse>

    companion object {
        fun getApi(): UserApi? {
            return RemoteDataSource.client?.create(UserApi::class.java)
        }
    }
}
```

Create HTTP Client with OkHTTP
```
object RemoteDataSource {
    var mHttpLoggingInterceptor = HttpLoggingInterceptor()
        .setLevel(HttpLoggingInterceptor.Level.BODY)

    var mOkHttpClient = OkHttpClient
        .Builder()
        .addInterceptor(mHttpLoggingInterceptor)
        .build()

    var retrofit: Retrofit? = null

    val client: Retrofit?
        get() {
            if (retrofit == null) {
                retrofit = Retrofit.Builder()
                    .baseUrl("http://restapi.adequateshop.com")
                    .client(mOkHttpClient)
                    .addConverterFactory(GsonConverterFactory.create())
                    .build()
            }
            return retrofit
        }
}
```

Call API from LoginRepository
```
suspend fun login(username: String, password: String): Result<LoggedInUser> {
        try {
            val request = LoginRequest(username, password)
            val result = UserApi.getApi()?.loginUser(request)
            if ((result?.code() == 200) && (result.body()?.code == 0)) {
                val user = LoggedInUser(
                    result.body()?.data?.id.toString(),
                    result.body()?.data?.name.toString()
                )
                return Result.Success(user)
            } else {
                return Result.Error(IOException("Error"))
            }
        } catch (e: Throwable) {
            e.printStackTrace()
            return Result.Error(IOException("Error logging in", e))
        }
    }
```

## Step 3 :: Blocking code vs Non-Blocking
* Working with [Kotlin coroutine](https://kotlinlang.org/docs/coroutines-overview.html)
* [Kotlin coroutines on Android](https://developer.android.com/kotlin/coroutines)

Call suspend function with Kotlin coroutine

LoginViewModel
```
fun login(username: String, password: String) {
        // can be launched in a separate asynchronous job
        viewModelScope.launch {
            val result = loginRepository.login(username, password)

            if (result is Result.Success) {
                _loginResult.value =
                    LoginResult(success = LoggedInUserView(displayName = result.data.displayName))
            } else {
                _loginResult.value = LoginResult(error = R.string.login_failed)
            }
        }
    }
```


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

## Step 4 :: Working data in Local database (sqlite) with [Room](https://developer.android.com/training/data-storage/room)
* Room
* Work manager

Add dependencies of Room and Work mananer
```
plugins {
    id 'kotlin-kapt'
}

dependencies {

    // Room for database
    implementation 'androidx.room:room-ktx:2.4.3'
    implementation 'androidx.room:room-runtime:2.4.3'
    annotationProcessor 'androidx.room:room-compiler:2.4.3'
    kapt 'androidx.room:room-compiler:2.4.3'

    // Worker
    implementation 'androidx.work:work-runtime-ktx:2.7.1'
    
}
```

### Create DemoDatabase
* Entity
* DAO (Data Access Object)
* Room Database

```
import android.content.Context
import androidx.lifecycle.LiveData
import androidx.room.*

@Entity
data class Demo constructor(val message: String, @PrimaryKey val id: Int = 0)


@Dao
interface DemoDao {
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertDemo(demo: Demo)

    @get:Query("select * from Demo where id = 0")
    val demoLiveData: LiveData<Demo?>
}

@Database(entities = [Demo::class], version = 1, exportSchema = false)
abstract class DemoDatabase : RoomDatabase() {
    abstract val demoDao: DemoDao
}

private lateinit var INSTANCE: DemoDatabase

fun getDatabase(context: Context): DemoDatabase {
    synchronized(DemoDatabase::class) {
        if (!::INSTANCE.isInitialized) {
            INSTANCE = Room
                .databaseBuilder(
                    context,
                    DemoDatabase::class.java,
                    "demo_db"
                )
                .fallbackToDestructiveMigration()
                .build()
        }
    }
    return INSTANCE
}
```

Create Repository with Coroutin + Background Thread
```
class DemoRepository(val demoDao: DemoDao) {
    fun tryInsertData() {
        CoroutineScope(Dispatchers.IO).launch {
            println("========== Run worker ===========")
            demoDao.insertDemo(Demo("new data"))
        }
    }
}
```

Call database from WorkManager => KotlinCoroutinesApp
```
import android.app.Application
import androidx.work.*
import androidx.work.ExistingPeriodicWorkPolicy.KEEP
import com.example.demo.jobs.MyDemoWork
import java.util.concurrent.TimeUnit

class KotlinCoroutinesApp : Application() {
    override fun onCreate() {
        super.onCreate()
        setupWorkManagerJob()
    }

    private fun setupWorkManagerJob() {
        val workManagerConfiguration = Configuration.Builder()
            .setWorkerFactory(MyDemoWork.Factory())
            .build()
        WorkManager.initialize(this, workManagerConfiguration)

         val constraints = Constraints.Builder()
            .setRequiresCharging(false)
            .setRequiredNetworkType(NetworkType.NOT_REQUIRED)
            .build()

        // Specify that the work should attempt to run every minute
        val work = PeriodicWorkRequestBuilder<MyDemoWork>(1, TimeUnit.MINUTES)
            .setConstraints(constraints)
            .build()

        // Enqueue it work WorkManager, keeping any previously scheduled jobs for the same
        // work.
        WorkManager.getInstance(this)
            .enqueueUniquePeriodicWork(MyDemoWork::class.java.name, KEEP, work)
    }
}

```

MyDemoWork
```
import android.content.Context
import androidx.work.CoroutineWorker
import androidx.work.ListenableWorker
import androidx.work.WorkerFactory
import androidx.work.WorkerParameters
import com.example.demo.data.local.getDatabase


class MyDemoWork(context: Context, params: WorkerParameters) :
    CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        val database = getDatabase(applicationContext)
        val repository = DemoRepository(database.demoDao)

        return try {
            repository.tryInsertData()
            Result.success()
        } catch (error: Error) {
            Result.failure()
        }
    }

    class Factory() : WorkerFactory() {
        override fun createWorker(appContext: Context, workerClassName: String, workerParameters: WorkerParameters): ListenableWorker? {
            return MyDemoWork(appContext, workerParameters)
        }

    }
}
```


Register workmanager in AndroidManifest.xml
```
<application
        android:name=".KotlinCoroutinesApp"

...

       <provider
            android:name="androidx.startup.InitializationProvider"
            android:authorities="${applicationId}.androidx-startup"
            android:exported="false"
            tools:node="merge">
            <meta-data
                android:name="androidx.work.WorkManagerInitializer"
                android:value="androidx.startup"
                tools:node="remove" />
        </provider>

    </application>

```
