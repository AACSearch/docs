# React Native Setup

Complete guide to installing and configuring search functionality in React Native applications.

## Prerequisites

- Node.js 16.x or higher
- React Native 0.70 or higher
- npm or yarn package manager
- iOS: Xcode 14+ and CocoaPods
- Android: Android Studio with SDK 23+

## Installation

### 1. Install the Package

Using npm:

```bash
npm install @searchkit/react-native
```

Using yarn:

```bash
yarn add @searchkit/react-native
```

### 2. Install Native Dependencies

#### iOS Setup

```bash
cd ios
pod install
cd ..
```

Update your `ios/Podfile`:

```ruby
platform :ios, '13.0'

target 'YourApp' do
  config = use_native_modules!

  use_react_native!(
    :path => config[:reactNativePath],
    :hermes_enabled => true
  )

  pod 'SearchKit', '~> 4.0'
end
```

#### Android Setup

Update `android/build.gradle`:

```gradle
buildscript {
    ext {
        buildToolsVersion = "33.0.0"
        minSdkVersion = 23
        compileSdkVersion = 33
        targetSdkVersion = 33
    }
}
```

Update `android/app/build.gradle`:

```gradle
dependencies {
    implementation project(':@searchkit_react-native')
    implementation 'com.algolia:instantsearch-android:3.+'
    implementation 'androidx.recyclerview:recyclerview:1.3.0'
}
```

### 3. Link Native Modules

For React Native 0.60+, auto-linking handles most dependencies. For older versions:

```bash
react-native link @searchkit/react-native
```

## Configuration

### Initialize Search Client

Create `src/config/search.js`:

```javascript
import { SearchClient } from '@searchkit/react-native';

export const searchClient = new SearchClient({
  apiKey: 'YOUR_API_KEY',
  appId: 'YOUR_APP_ID',
  indexName: 'your_index',
  timeout: 5000,
  enableOffline: true,
  enableAnalytics: true,
});

export const searchConfig = {
  hitsPerPage: 20,
  attributesToRetrieve: ['*'],
  attributesToHighlight: ['title', 'description'],
  highlightPreTag: '<mark>',
  highlightPostTag: '</mark>',
  facets: ['category', 'brand', 'price_range'],
};
```

### Environment Variables

Create `.env` file:

```bash
SEARCH_API_KEY=your_api_key
SEARCH_APP_ID=your_app_id
SEARCH_INDEX_NAME=products
SEARCH_API_URL=https://api.search.com
```

Install environment package:

```bash
npm install react-native-config
```

Update configuration to use environment variables:

```javascript
import Config from 'react-native-config';

export const searchClient = new SearchClient({
  apiKey: Config.SEARCH_API_KEY,
  appId: Config.SEARCH_APP_ID,
  indexName: Config.SEARCH_INDEX_NAME,
});
```

## Provider Setup

Wrap your app with the SearchProvider in `App.js`:

```javascript
import React from 'react';
import { SearchProvider } from '@searchkit/react-native';
import { searchClient, searchConfig } from './src/config/search';
import { NavigationContainer } from '@react-navigation/native';
import MainNavigator from './src/navigation/MainNavigator';

export default function App() {
  return (
    <SearchProvider client={searchClient} config={searchConfig}>
      <NavigationContainer>
        <MainNavigator />
      </NavigationContainer>
    </SearchProvider>
  );
}
```

## TypeScript Configuration

Install TypeScript dependencies:

```bash
npm install --save-dev @types/react @types/react-native typescript
```

Create `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "commonjs",
    "lib": ["es2017", "es2019", "es2020"],
    "jsx": "react-native",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "types": ["react-native", "@searchkit/react-native"]
  },
  "exclude": ["node_modules", "babel.config.js", "metro.config.js"]
}
```

Type definitions:

```typescript
// src/types/search.ts
export interface SearchResult {
  objectID: string;
  title: string;
  description: string;
  image: string;
  price: number;
  category: string;
  brand: string;
  rating: number;
  inStock: boolean;
}

export interface SearchState {
  query: string;
  results: SearchResult[];
  facets: Record<string, any>;
  isLoading: boolean;
  error: Error | null;
  page: number;
  hasMore: boolean;
}
```

## Platform-Specific Configuration

### iOS Permissions

Update `ios/YourApp/Info.plist`:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <false/>
    <key>NSExceptionDomains</key>
    <dict>
        <key>api.search.com</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <false/>
            <key>NSIncludesSubdomains</key>
            <true/>
        </dict>
    </dict>
</dict>
```

### Android Permissions

Update `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest>
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <application
        android:usesCleartextTraffic="false"
        android:networkSecurityConfig="@xml/network_security_config">
    </application>
</manifest>
```

Create `android/app/src/main/res/xml/network_security_config.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="false">
        <domain includeSubdomains="true">api.search.com</domain>
    </domain-config>
</network-security-config>
```

## Testing the Installation

Create a test component:

```javascript
import React from 'react';
import { View, Text, Button, Alert } from 'react-native';
import { useSearch } from '@searchkit/react-native';

export default function TestSearch() {
  const { search, isLoading } = useSearch();

  const testConnection = async () => {
    try {
      const results = await search('test');
      Alert.alert('Success', `Found ${results.length} results`);
    } catch (error) {
      Alert.alert('Error', error.message);
    }
  };

  return (
    <View style={{ padding: 20 }}>
      <Text>Search Installation Test</Text>
      <Button
        title={isLoading ? 'Testing...' : 'Test Search'}
        onPress={testConnection}
        disabled={isLoading}
      />
    </View>
  );
}
```

## Troubleshooting

### Common Issues

**iOS Build Fails:**
```bash
cd ios
pod deintegrate
pod cache clean --all
pod install
cd ..
npx react-native run-ios
```

**Android Build Fails:**
```bash
cd android
./gradlew clean
cd ..
npx react-native run-android
```

**Metro Bundler Issues:**
```bash
watchman watch-del-all
rm -rf node_modules
rm -rf $TMPDIR/react-*
npm install
npm start -- --reset-cache
```

**Network Errors:**
- Check API credentials
- Verify network connectivity
- Review firewall/proxy settings
- Check SSL certificate configuration

## Next Steps

- [Mobile-Optimized Components](./components.md)
- [Offline Search Capabilities](./offline.md)
- [Performance Optimization](./performance.md)
