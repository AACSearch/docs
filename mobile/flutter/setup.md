# Flutter Plugin Installation

Complete guide to installing and configuring search functionality in Flutter applications.

## Prerequisites

- Flutter SDK 3.0 or higher
- Dart 2.17 or higher
- iOS: Xcode 14+ and CocoaPods
- Android: Android Studio with SDK 23+

## Installation

### 1. Add Dependencies

Add to your `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter

  # Search SDK
  searchkit: ^4.0.0

  # HTTP client
  http: ^1.1.0

  # State management
  provider: ^6.1.0
  # OR
  riverpod: ^2.4.0
  # OR
  flutter_bloc: ^8.1.3

  # Utilities
  dio: ^5.3.0
  shared_preferences: ^2.2.0
  cached_network_image: ^3.3.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.0
  build_runner: ^2.4.0
```

Install dependencies:

```bash
flutter pub get
```

### 2. Platform-Specific Configuration

#### iOS Configuration

Update `ios/Podfile`:

```ruby
platform :ios, '13.0'

target 'Runner' do
  use_frameworks!
  use_modular_headers!

  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))

  pod 'SearchKit', '~> 4.0'
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '13.0'
    end
  end
end
```

Update `ios/Runner/Info.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- ... existing entries ... -->

    <!-- Network Security -->
    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSAllowsArbitraryLoads</key>
        <false/>
    </dict>

    <!-- Permissions -->
    <key>NSCameraUsageDescription</key>
    <string>We need camera access for visual search</string>
    <key>NSMicrophoneUsageDescription</key>
    <string>We need microphone access for voice search</string>
</dict>
</plist>
```

#### Android Configuration

Update `android/app/build.gradle`:

```gradle
android {
    compileSdkVersion 34

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = '17'
    }

    defaultConfig {
        applicationId "com.example.searchapp"
        minSdkVersion 23
        targetSdkVersion 34
        versionCode flutterVersionCode.toInteger()
        versionName flutterVersionName

        // Enable multidex
        multiDexEnabled true
    }

    buildTypes {
        release {
            signingConfig signingConfigs.debug
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'androidx.multidex:multidex:2.0.1'
    implementation 'com.algolia:instantsearch-android:3.+'
}
```

Update `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Permissions -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <application
        android:label="SearchApp"
        android:name="${applicationName}"
        android:icon="@mipmap/ic_launcher"
        android:usesCleartextTraffic="false">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTop"
            android:theme="@style/LaunchTheme"
            android:configChanges="orientation|keyboardHidden|keyboard|screenSize|smallestScreenSize|locale|layoutDirection|fontScale|screenLayout|density|uiMode"
            android:hardwareAccelerated="true"
            android:windowSoftInputMode="adjustResize">

            <meta-data
              android:name="io.flutter.embedding.android.NormalTheme"
              android:resource="@style/NormalTheme" />

            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>

        <meta-data
            android:name="flutterEmbedding"
            android:value="2" />
    </application>
</manifest>
```

## Configuration

### Create Search Configuration

Create `lib/config/search_config.dart`:

```dart
class SearchConfig {
  static const String apiKey = String.fromEnvironment(
    'SEARCH_API_KEY',
    defaultValue: 'YOUR_API_KEY',
  );

  static const String appId = String.fromEnvironment(
    'SEARCH_APP_ID',
    defaultValue: 'YOUR_APP_ID',
  );

  static const String indexName = String.fromEnvironment(
    'SEARCH_INDEX_NAME',
    defaultValue: 'products',
  );

  static const String baseUrl = 'https://api.search.com';

  static const int timeout = 5000; // milliseconds
  static const int maxResults = 20;
  static const bool enableCache = true;
  static const bool enableOffline = true;
  static const bool enableAnalytics = true;

  static const List<String> attributesToRetrieve = [
    'objectID',
    'title',
    'description',
    'image',
    'price',
    'category',
    'brand',
    'rating',
    'inStock',
  ];

  static const List<String> attributesToHighlight = [
    'title',
    'description',
  ];

  static const Map<String, dynamic> searchParameters = {
    'hitsPerPage': maxResults,
    'highlightPreTag': '<mark>',
    'highlightPostTag': '</mark>',
  };
}
```

### Environment Variables

Create `lib/config/env.dart`:

```dart
class Env {
  static const String searchApiKey = String.fromEnvironment('SEARCH_API_KEY');
  static const String searchAppId = String.fromEnvironment('SEARCH_APP_ID');
  static const String searchIndexName = String.fromEnvironment('SEARCH_INDEX_NAME');

  static bool get isProduction =>
      const String.fromEnvironment('ENVIRONMENT') == 'production';

  static void validate() {
    if (searchApiKey.isEmpty) {
      throw Exception('SEARCH_API_KEY is not set');
    }
    if (searchAppId.isEmpty) {
      throw Exception('SEARCH_APP_ID is not set');
    }
    if (searchIndexName.isEmpty) {
      throw Exception('SEARCH_INDEX_NAME is not set');
    }
  }
}
```

Run with environment variables:

```bash
flutter run --dart-define=SEARCH_API_KEY=your_key \
            --dart-define=SEARCH_APP_ID=your_app_id \
            --dart-define=SEARCH_INDEX_NAME=products \
            --dart-define=ENVIRONMENT=development
```

### Initialize Search Client

Create `lib/services/search_service.dart`:

```dart
import 'package:searchkit/searchkit.dart';
import 'package:dio/dio.dart';
import '../config/search_config.dart';

class SearchService {
  static SearchService? _instance;
  late final SearchClient _client;
  late final Dio _dio;

  SearchService._() {
    _dio = Dio(BaseOptions(
      baseUrl: SearchConfig.baseUrl,
      connectTimeout: Duration(milliseconds: SearchConfig.timeout),
      receiveTimeout: Duration(milliseconds: SearchConfig.timeout),
      headers: {
        'X-API-Key': SearchConfig.apiKey,
        'Content-Type': 'application/json',
      },
    ));

    _client = SearchClient(
      apiKey: SearchConfig.apiKey,
      appId: SearchConfig.appId,
      indexName: SearchConfig.indexName,
      dio: _dio,
      enableCache: SearchConfig.enableCache,
      enableOffline: SearchConfig.enableOffline,
      enableAnalytics: SearchConfig.enableAnalytics,
    );
  }

  factory SearchService() {
    _instance ??= SearchService._();
    return _instance!;
  }

  SearchClient get client => _client;

  Future<SearchResults> search(
    String query, {
    Map<String, dynamic>? parameters,
  }) async {
    return await _client.search(
      query,
      parameters: {
        ...SearchConfig.searchParameters,
        ...?parameters,
      },
    );
  }

  Future<List<SearchSuggestion>> getSuggestions(String query) async {
    return await _client.getSuggestions(query);
  }

  void dispose() {
    _client.dispose();
    _dio.close();
  }
}
```

### Initialize in Main

Update `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'config/env.dart';
import 'services/search_service.dart';
import 'screens/search_screen.dart';

void main() {
  // Validate environment variables
  Env.validate();

  // Initialize search service
  final searchService = SearchService();

  runApp(
    MultiProvider(
      providers: [
        Provider<SearchService>.value(value: searchService),
      ],
      child: const MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Search App',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.blue),
        useMaterial3: true,
      ),
      home: const SearchScreen(),
    );
  }
}
```

## Models

### Create Search Models

Create `lib/models/search_result.dart`:

```dart
class SearchResult {
  final String objectId;
  final String title;
  final String description;
  final String image;
  final double price;
  final String category;
  final String brand;
  final double? rating;
  final bool inStock;
  final Map<String, dynamic>? highlightResult;

  SearchResult({
    required this.objectId,
    required this.title,
    required this.description,
    required this.image,
    required this.price,
    required this.category,
    required this.brand,
    this.rating,
    required this.inStock,
    this.highlightResult,
  });

  factory SearchResult.fromJson(Map<String, dynamic> json) {
    return SearchResult(
      objectId: json['objectID'] as String,
      title: json['title'] as String,
      description: json['description'] as String? ?? '',
      image: json['image'] as String? ?? '',
      price: (json['price'] as num?)?.toDouble() ?? 0.0,
      category: json['category'] as String? ?? '',
      brand: json['brand'] as String? ?? '',
      rating: (json['rating'] as num?)?.toDouble(),
      inStock: json['inStock'] as bool? ?? true,
      highlightResult: json['_highlightResult'] as Map<String, dynamic>?,
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'objectID': objectId,
      'title': title,
      'description': description,
      'image': image,
      'price': price,
      'category': category,
      'brand': brand,
      'rating': rating,
      'inStock': inStock,
      '_highlightResult': highlightResult,
    };
  }
}
```

Create `lib/models/search_state.dart`:

```dart
import 'search_result.dart';

class SearchState {
  final String query;
  final List<SearchResult> results;
  final bool isLoading;
  final String? error;
  final int totalResults;
  final int page;
  final bool hasMore;
  final Map<String, List<FacetValue>>? facets;

  const SearchState({
    this.query = '',
    this.results = const [],
    this.isLoading = false,
    this.error,
    this.totalResults = 0,
    this.page = 0,
    this.hasMore = false,
    this.facets,
  });

  SearchState copyWith({
    String? query,
    List<SearchResult>? results,
    bool? isLoading,
    String? error,
    int? totalResults,
    int? page,
    bool? hasMore,
    Map<String, List<FacetValue>>? facets,
  }) {
    return SearchState(
      query: query ?? this.query,
      results: results ?? this.results,
      isLoading: isLoading ?? this.isLoading,
      error: error,
      totalResults: totalResults ?? this.totalResults,
      page: page ?? this.page,
      hasMore: hasMore ?? this.hasMore,
      facets: facets ?? this.facets,
    );
  }
}

class FacetValue {
  final String value;
  final int count;
  final bool isRefined;

  const FacetValue({
    required this.value,
    required this.count,
    this.isRefined = false,
  });
}
```

## Testing Installation

Create `test/search_service_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:searchapp/services/search_service.dart';

void main() {
  group('SearchService', () {
    late SearchService searchService;

    setUp(() {
      searchService = SearchService();
    });

    test('should initialize successfully', () {
      expect(searchService, isNotNull);
      expect(searchService.client, isNotNull);
    });

    test('should perform search', () async {
      final results = await searchService.search('test');
      expect(results, isNotNull);
      expect(results.hits, isList);
    });

    test('should get suggestions', () async {
      final suggestions = await searchService.getSuggestions('test');
      expect(suggestions, isNotNull);
      expect(suggestions, isList);
    });
  });
}
```

Run tests:

```bash
flutter test
```

## Build and Run

### Debug Mode

```bash
flutter run
```

### Release Mode

#### iOS

```bash
flutter build ios --release
```

#### Android

```bash
flutter build apk --release
# OR for app bundle
flutter build appbundle --release
```

## Troubleshooting

### Common Issues

**Build fails on iOS:**
```bash
cd ios
pod deintegrate
pod cache clean --all
pod install
cd ..
flutter clean
flutter pub get
flutter run
```

**Build fails on Android:**
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter run
```

**Dependency conflicts:**
```bash
flutter pub upgrade --major-versions
flutter pub get
```

**Cache issues:**
```bash
flutter clean
flutter pub cache repair
flutter pub get
```

## Next Steps

- [Flutter Search Widgets](./widgets.md)
- [State Management Patterns](./state-management.md)
