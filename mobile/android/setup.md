# Android SDK Installation

Complete guide to installing and configuring the search SDK for Android applications.

## Prerequisites

- Android Studio Arctic Fox (2020.3.1) or higher
- Minimum SDK: API 23 (Android 6.0)
- Target SDK: API 34 (Android 14)
- Kotlin 1.9.0 or higher / Java 17
- Gradle 8.0 or higher

## Installation

### 1. Add Repository

Add to your project-level `build.gradle` or `settings.gradle.kts`:

```groovy
// build.gradle (Project)
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```

Or for Kotlin DSL (`settings.gradle.kts`):

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

### 2. Add Dependencies

Add to your app-level `build.gradle`:

```groovy
// build.gradle (Module: app)
android {
    compileSdk 34

    defaultConfig {
        applicationId "com.example.searchapp"
        minSdk 23
        targetSdk 34
        versionCode 1
        versionName "1.0"

        multiDexEnabled true
    }

    buildFeatures {
        viewBinding true
        compose true
    }

    composeOptions {
        kotlinCompilerExtensionVersion '1.5.3'
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = '17'
    }
}

dependencies {
    // AndroidX Core
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.11.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'

    // Lifecycle
    implementation 'androidx.lifecycle:lifecycle-runtime-ktx:2.7.0'
    implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.7.0'
    implementation 'androidx.lifecycle:lifecycle-livedata-ktx:2.7.0'

    // Coroutines
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3'

    // Search SDK
    implementation 'com.searchkit:searchkit-android:4.0.0'

    // Networking
    implementation 'com.squareup.retrofit2:retrofit:2.9.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
    implementation 'com.squareup.okhttp3:logging-interceptor:4.12.0'

    // Image Loading
    implementation 'io.coil-kt:coil:2.5.0'
    implementation 'io.coil-kt:coil-compose:2.5.0'

    // Jetpack Compose (Optional)
    def composeBom = platform('androidx.compose:compose-bom:2023.10.01')
    implementation composeBom
    implementation 'androidx.compose.ui:ui'
    implementation 'androidx.compose.ui:ui-tooling-preview'
    implementation 'androidx.compose.material3:material3'
    implementation 'androidx.activity:activity-compose:1.8.2'

    // Testing
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.1.5'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'
}
```

Or for Kotlin DSL (`build.gradle.kts`):

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.searchapp"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.searchapp"
        minSdk = 23
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"

        multiDexEnabled = true
    }

    buildFeatures {
        viewBinding = true
        compose = true
    }

    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.3"
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = "17"
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")

    // Search SDK
    implementation("com.searchkit:searchkit-android:4.0.0")

    // Networking
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")

    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")

    // Image Loading
    implementation("io.coil-kt:coil:2.5.0")
}
```

### 3. Sync Project

Click **Sync Now** or run:

```bash
./gradlew build
```

## Configuration

### 1. Update AndroidManifest.xml

Add required permissions and configuration:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <!-- Permissions -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <application
        android:name=".SearchApplication"
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.SearchApp"
        android:usesCleartextTraffic="false"
        tools:targetApi="31">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/Theme.SearchApp">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>

</manifest>
```

### 2. Network Security Configuration

Create `res/xml/network_security_config.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="false">
        <domain includeSubdomains="true">api.search.com</domain>
        <pin-set expiration="2025-12-31">
            <pin digest="SHA-256">your-certificate-pin-here</pin>
        </pin-set>
    </domain-config>
</network-security-config>
```

Reference it in `AndroidManifest.xml`:

```xml
<application
    android:networkSecurityConfig="@xml/network_security_config"
    ...>
```

### 3. Create Configuration Class

Create `SearchConfig.kt`:

```kotlin
package com.example.searchapp.config

object SearchConfig {
    // Read from BuildConfig or environment
    val API_KEY: String
        get() = BuildConfig.SEARCH_API_KEY

    val APP_ID: String
        get() = BuildConfig.SEARCH_APP_ID

    val INDEX_NAME: String
        get() = BuildConfig.SEARCH_INDEX_NAME

    const val BASE_URL = "https://api.search.com"
    const val TIMEOUT_SECONDS = 10L

    // Search Configuration
    const val MAX_RESULTS = 20
    const val ENABLE_CACHE = true
    const val ENABLE_OFFLINE = true
    const val ENABLE_ANALYTICS = true

    val ATTRIBUTES_TO_RETRIEVE = listOf(
        "objectID",
        "title",
        "description",
        "image",
        "price",
        "category",
        "brand",
        "rating",
        "inStock"
    )

    val ATTRIBUTES_TO_HIGHLIGHT = listOf(
        "title",
        "description"
    )

    fun validate() {
        require(API_KEY.isNotEmpty()) { "API Key is required" }
        require(APP_ID.isNotEmpty()) { "App ID is required" }
        require(INDEX_NAME.isNotEmpty()) { "Index name is required" }
    }
}
```

### 4. Configure Build Variants

Update `build.gradle`:

```groovy
android {
    buildTypes {
        debug {
            buildConfigField "String", "SEARCH_API_KEY", "\"${project.findProperty('SEARCH_API_KEY_DEV') ?: 'dev_key'}\""
            buildConfigField "String", "SEARCH_APP_ID", "\"${project.findProperty('SEARCH_APP_ID_DEV') ?: 'dev_app'}\""
            buildConfigField "String", "SEARCH_INDEX_NAME", "\"products_dev\""
        }

        release {
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'

            buildConfigField "String", "SEARCH_API_KEY", "\"${project.findProperty('SEARCH_API_KEY_PROD') ?: ''}\""
            buildConfigField "String", "SEARCH_APP_ID", "\"${project.findProperty('SEARCH_APP_ID_PROD') ?: ''}\""
            buildConfigField "String", "SEARCH_INDEX_NAME", "\"products\""
        }
    }
}
```

Create `gradle.properties` (add to `.gitignore`):

```properties
SEARCH_API_KEY_DEV=your_dev_api_key
SEARCH_APP_ID_DEV=your_dev_app_id
SEARCH_API_KEY_PROD=your_prod_api_key
SEARCH_APP_ID_PROD=your_prod_app_id
```

### 5. Create Search Client

Create `SearchClient.kt`:

```kotlin
package com.example.searchapp.data

import com.example.searchapp.config.SearchConfig
import com.searchkit.SearchSDK
import okhttp3.OkHttpClient
import okhttp3.logging.HttpLoggingInterceptor
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory
import java.util.concurrent.TimeUnit

class SearchClient private constructor() {
    private val okHttpClient: OkHttpClient
    private val retrofit: Retrofit
    private val searchService: SearchService

    init {
        // Configure OkHttp
        val loggingInterceptor = HttpLoggingInterceptor().apply {
            level = if (BuildConfig.DEBUG) {
                HttpLoggingInterceptor.Level.BODY
            } else {
                HttpLoggingInterceptor.Level.NONE
            }
        }

        okHttpClient = OkHttpClient.Builder()
            .connectTimeout(SearchConfig.TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .readTimeout(SearchConfig.TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .writeTimeout(SearchConfig.TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .addInterceptor { chain ->
                val request = chain.request().newBuilder()
                    .addHeader("X-API-Key", SearchConfig.API_KEY)
                    .addHeader("X-App-Id", SearchConfig.APP_ID)
                    .build()
                chain.proceed(request)
            }
            .addInterceptor(loggingInterceptor)
            .build()

        // Configure Retrofit
        retrofit = Retrofit.Builder()
            .baseUrl(SearchConfig.BASE_URL)
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create())
            .build()

        searchService = retrofit.create(SearchService::class.java)
    }

    suspend fun search(
        query: String,
        parameters: Map<String, Any> = emptyMap()
    ): SearchResponse {
        val params = parameters.toMutableMap().apply {
            putIfAbsent("hitsPerPage", SearchConfig.MAX_RESULTS)
            putIfAbsent("attributesToRetrieve", SearchConfig.ATTRIBUTES_TO_RETRIEVE)
            putIfAbsent("attributesToHighlight", SearchConfig.ATTRIBUTES_TO_HIGHLIGHT)
        }

        return searchService.search(
            indexName = SearchConfig.INDEX_NAME,
            query = query,
            parameters = params
        )
    }

    suspend fun getSuggestions(query: String): List<String> {
        return searchService.getSuggestions(
            indexName = SearchConfig.INDEX_NAME,
            query = query
        ).suggestions
    }

    companion object {
        @Volatile
        private var instance: SearchClient? = null

        fun getInstance(): SearchClient {
            return instance ?: synchronized(this) {
                instance ?: SearchClient().also { instance = it }
            }
        }
    }
}
```

### 6. Create Data Models

Create `SearchModels.kt`:

```kotlin
package com.example.searchapp.data

import com.google.gson.annotations.SerializedName

data class SearchResult(
    @SerializedName("objectID")
    val objectId: String,
    val title: String,
    val description: String = "",
    val image: String = "",
    val price: Double,
    val category: String = "",
    val brand: String = "",
    val rating: Double? = null,
    val inStock: Boolean = true,
    @SerializedName("_highlightResult")
    val highlightResult: Map<String, Any>? = null
)

data class SearchResponse(
    val hits: List<SearchResult>,
    val nbHits: Int,
    val page: Int,
    val nbPages: Int,
    val hitsPerPage: Int,
    val processingTimeMS: Int,
    val query: String,
    val params: String
)

data class SuggestionsResponse(
    val suggestions: List<String>
)
```

### 7. Create Application Class

Create `SearchApplication.kt`:

```kotlin
package com.example.searchapp

import android.app.Application
import com.example.searchapp.config.SearchConfig
import com.example.searchapp.data.SearchClient

class SearchApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        // Validate configuration
        try {
            SearchConfig.validate()
        } catch (e: IllegalArgumentException) {
            throw RuntimeException("Search configuration error: ${e.message}", e)
        }

        // Initialize search client
        SearchClient.getInstance()
    }
}
```

### 8. ProGuard Rules

Create/update `proguard-rules.pro`:

```proguard
# SearchKit SDK
-keep class com.searchkit.** { *; }
-keepattributes Signature
-keepattributes *Annotation*

# Retrofit
-keepattributes Signature
-keepattributes Exceptions
-dontwarn retrofit2.**
-keep class retrofit2.** { *; }

# OkHttp
-dontwarn okhttp3.**
-dontwarn okio.**
-keep class okhttp3.** { *; }
-keep interface okhttp3.** { *; }

# Gson
-keepattributes Signature
-keepattributes *Annotation*
-dontwarn sun.misc.**
-keep class com.google.gson.** { *; }
-keep class * implements com.google.gson.TypeAdapter
-keep class * implements com.google.gson.TypeAdapterFactory
-keep class * implements com.google.gson.JsonSerializer
-keep class * implements com.google.gson.JsonDeserializer

# Keep data models
-keep class com.example.searchapp.data.** { *; }
```

## Testing Installation

Create `SearchClientTest.kt`:

```kotlin
package com.example.searchapp

import com.example.searchapp.data.SearchClient
import kotlinx.coroutines.runBlocking
import org.junit.Assert.*
import org.junit.Before
import org.junit.Test

class SearchClientTest {
    private lateinit var searchClient: SearchClient

    @Before
    fun setup() {
        searchClient = SearchClient.getInstance()
    }

    @Test
    fun testSearchClient_initialized() {
        assertNotNull(searchClient)
    }

    @Test
    fun testSearch_returnsResults() = runBlocking {
        val response = searchClient.search("test")
        assertNotNull(response)
        assertTrue(response.hits.isNotEmpty())
    }

    @Test
    fun testSuggestions_returnsList() = runBlocking {
        val suggestions = searchClient.getSuggestions("test")
        assertNotNull(suggestions)
        assertTrue(suggestions.isNotEmpty())
    }
}
```

Run tests:

```bash
./gradlew test
```

## Build and Run

### Debug Build

```bash
./gradlew assembleDebug
./gradlew installDebug
```

### Release Build

```bash
./gradlew assembleRelease
```

## Troubleshooting

### Common Issues

**Build Errors:**
```bash
# Clean and rebuild
./gradlew clean
./gradlew build

# Clear cache
./gradlew clean --no-build-cache
rm -rf .gradle
```

**Dependency Conflicts:**
```bash
# View dependency tree
./gradlew app:dependencies

# Force dependency version
implementation('com.squareup.okhttp3:okhttp:4.12.0') {
    force = true
}
```

**Network Errors:**
- Check API credentials in `gradle.properties`
- Verify `AndroidManifest.xml` permissions
- Test with curl:
```bash
curl -X POST https://api.search.com/search \
  -H "X-API-Key: YOUR_API_KEY" \
  -d '{"query": "test"}'
```

**ProGuard Issues:**
- Check `proguard-rules.pro` configuration
- Test release build: `./gradlew assembleRelease`
- View mapping file: `app/build/outputs/mapping/release/mapping.txt`

## Next Steps

- [Kotlin Integration with Jetpack Compose](./kotlin.md)
- [Java Support](./java.md)
