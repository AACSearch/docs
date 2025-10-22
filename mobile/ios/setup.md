# iOS SDK Installation

Complete guide to installing and configuring the search SDK for iOS applications.

## Prerequisites

- macOS with Xcode 14.0 or higher
- iOS 13.0 or higher deployment target
- Swift 5.7 or higher
- CocoaPods 1.12 or higher

## Installation Methods

### Swift Package Manager (Recommended)

#### 1. Add Package Dependency

In Xcode:

1. Open your project
2. Go to **File > Add Package Dependencies...**
3. Enter the repository URL:
   ```
   https://github.com/searchkit/searchkit-ios.git
   ```
4. Select version: **4.0.0** or higher
5. Click **Add Package**

#### 2. Add to Package.swift

For Swift Package projects, add to `Package.swift`:

```swift
// swift-tools-version:5.7
import PackageDescription

let package = Package(
    name: "SearchApp",
    platforms: [
        .iOS(.v13)
    ],
    dependencies: [
        .package(
            url: "https://github.com/searchkit/searchkit-ios.git",
            from: "4.0.0"
        )
    ],
    targets: [
        .target(
            name: "SearchApp",
            dependencies: [
                .product(name: "SearchKit", package: "searchkit-ios")
            ]
        )
    ]
)
```

### CocoaPods

#### 1. Install CocoaPods

```bash
sudo gem install cocoapods
```

#### 2. Initialize Podfile

```bash
cd YourProject
pod init
```

#### 3. Edit Podfile

```ruby
# Uncomment the next line to define a global platform for your project
platform :ios, '13.0'

target 'YourApp' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!

  # Pods for YourApp
  pod 'SearchKit', '~> 4.0'
  pod 'Alamofire', '~> 5.8'
  pod 'SwiftyJSON', '~> 5.0'

  target 'YourAppTests' do
    inherit! :search_paths
    # Pods for testing
  end

  target 'YourAppUITests' do
    # Pods for testing
  end
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '13.0'
    end
  end
end
```

#### 4. Install Dependencies

```bash
pod install
```

#### 5. Open Workspace

```bash
open YourApp.xcworkspace
```

### Carthage

#### 1. Install Carthage

```bash
brew install carthage
```

#### 2. Create Cartfile

```
github "searchkit/searchkit-ios" ~> 4.0
github "Alamofire/Alamofire" ~> 5.8
```

#### 3. Build Frameworks

```bash
carthage update --platform iOS --use-xcframeworks
```

#### 4. Add to Project

1. In Xcode, go to your target's **General** tab
2. Drag frameworks from `Carthage/Build` to **Frameworks, Libraries, and Embedded Content**
3. Select **Embed & Sign**

## Configuration

### 1. Update Info.plist

Add network security settings to `Info.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- Existing keys... -->

    <!-- App Transport Security Settings -->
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
                <key>NSExceptionRequiresForwardSecrecy</key>
                <true/>
                <key>NSExceptionMinimumTLSVersion</key>
                <string>TLSv1.2</string>
            </dict>
        </dict>
    </dict>

    <!-- Privacy Permissions -->
    <key>NSCameraUsageDescription</key>
    <string>We need camera access for visual search</string>
    <key>NSMicrophoneUsageDescription</key>
    <string>We need microphone access for voice search</string>
    <key>NSPhotoLibraryUsageDescription</key>
    <string>We need photo library access for image search</string>
</dict>
</plist>
```

### 2. Create Configuration File

Create `SearchConfig.swift`:

```swift
import Foundation

struct SearchConfig {
    // API Configuration
    static let apiKey = ProcessInfo.processInfo.environment["SEARCH_API_KEY"] ?? "YOUR_API_KEY"
    static let appId = ProcessInfo.processInfo.environment["SEARCH_APP_ID"] ?? "YOUR_APP_ID"
    static let indexName = ProcessInfo.processInfo.environment["SEARCH_INDEX_NAME"] ?? "products"

    static let baseURL = "https://api.search.com"
    static let timeout: TimeInterval = 10.0

    // Search Configuration
    static let maxResults = 20
    static let enableCache = true
    static let enableOffline = true
    static let enableAnalytics = true

    static let attributesToRetrieve = [
        "objectID",
        "title",
        "description",
        "image",
        "price",
        "category",
        "brand",
        "rating",
        "inStock"
    ]

    static let attributesToHighlight = [
        "title",
        "description"
    ]

    // Validation
    static func validate() throws {
        guard !apiKey.isEmpty && apiKey != "YOUR_API_KEY" else {
            throw SearchConfigError.invalidAPIKey
        }

        guard !appId.isEmpty && appId != "YOUR_APP_ID" else {
            throw SearchConfigError.invalidAppID
        }

        guard !indexName.isEmpty else {
            throw SearchConfigError.invalidIndexName
        }
    }
}

enum SearchConfigError: Error {
    case invalidAPIKey
    case invalidAppID
    case invalidIndexName

    var localizedDescription: String {
        switch self {
        case .invalidAPIKey:
            return "Invalid or missing API key"
        case .invalidAppID:
            return "Invalid or missing App ID"
        case .invalidIndexName:
            return "Invalid or missing index name"
        }
    }
}
```

### 3. Environment Variables Setup

Create `Config.xcconfig`:

```
// Development Configuration
SEARCH_API_KEY = your_dev_api_key
SEARCH_APP_ID = your_dev_app_id
SEARCH_INDEX_NAME = products_dev
```

Create `Config-Production.xcconfig`:

```
// Production Configuration
SEARCH_API_KEY = your_prod_api_key
SEARCH_APP_ID = your_prod_app_id
SEARCH_INDEX_NAME = products
```

Add to project:
1. Select your project in Xcode
2. Select your target
3. Go to **Build Settings**
4. Search for "Info.plist Other Linker Flags"
5. Add configuration files for each build configuration

### 4. Initialize Search Client

Create `SearchClient.swift`:

```swift
import Foundation
import SearchKit

class SearchClient {
    static let shared = SearchClient()

    private let client: SKSearchClient
    private let session: URLSession

    private init() {
        // Configure URL Session
        let configuration = URLSessionConfiguration.default
        configuration.timeoutIntervalForRequest = SearchConfig.timeout
        configuration.timeoutIntervalForResource = SearchConfig.timeout * 2
        configuration.requestCachePolicy = SearchConfig.enableCache ? .returnCacheDataElseLoad : .reloadIgnoringLocalCacheData

        self.session = URLSession(configuration: configuration)

        // Initialize Search Client
        self.client = SKSearchClient(
            apiKey: SearchConfig.apiKey,
            appId: SearchConfig.appId,
            indexName: SearchConfig.indexName,
            session: session
        )

        // Configure client options
        client.enableOffline = SearchConfig.enableOffline
        client.enableAnalytics = SearchConfig.enableAnalytics
    }

    func search(
        query: String,
        parameters: [String: Any]? = nil,
        completion: @escaping (Result<SearchResponse, Error>) -> Void
    ) {
        var searchParams = parameters ?? [:]
        searchParams["hitsPerPage"] = SearchConfig.maxResults
        searchParams["attributesToRetrieve"] = SearchConfig.attributesToRetrieve
        searchParams["attributesToHighlight"] = SearchConfig.attributesToHighlight

        client.search(query: query, parameters: searchParams, completion: completion)
    }

    func getSuggestions(
        query: String,
        completion: @escaping (Result<[String], Error>) -> Void
    ) {
        client.getSuggestions(query: query, completion: completion)
    }
}
```

### 5. Create Models

Create `SearchResult.swift`:

```swift
import Foundation

struct SearchResult: Codable, Identifiable {
    let objectID: String
    let title: String
    let description: String
    let image: String
    let price: Double
    let category: String
    let brand: String
    let rating: Double?
    let inStock: Bool
    let highlightResult: HighlightResult?

    var id: String { objectID }

    enum CodingKeys: String, CodingKey {
        case objectID
        case title
        case description
        case image
        case price
        case category
        case brand
        case rating
        case inStock
        case highlightResult = "_highlightResult"
    }
}

struct HighlightResult: Codable {
    let title: HighlightValue?
    let description: HighlightValue?
}

struct HighlightValue: Codable {
    let value: String
    let matchLevel: String
    let matchedWords: [String]
}

struct SearchResponse: Codable {
    let hits: [SearchResult]
    let nbHits: Int
    let page: Int
    let nbPages: Int
    let hitsPerPage: Int
    let processingTimeMS: Int
    let query: String
    let params: String
}
```

### 6. Initialize in AppDelegate

For UIKit apps, update `AppDelegate.swift`:

```swift
import UIKit
import SearchKit

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        // Validate configuration
        do {
            try SearchConfig.validate()
        } catch {
            print("Configuration error: \(error.localizedDescription)")
            return false
        }

        // Initialize search client
        _ = SearchClient.shared

        // Configure appearance
        configureAppearance()

        return true
    }

    private func configureAppearance() {
        // Configure navigation bar appearance
        let appearance = UINavigationBarAppearance()
        appearance.configureWithOpaqueBackground()
        UINavigationBar.appearance().standardAppearance = appearance
        UINavigationBar.appearance().scrollEdgeAppearance = appearance
    }
}
```

For SwiftUI apps, update the App file:

```swift
import SwiftUI
import SearchKit

@main
struct SearchApp: App {
    init() {
        // Validate configuration
        do {
            try SearchConfig.validate()
        } catch {
            print("Configuration error: \(error.localizedDescription)")
        }

        // Initialize search client
        _ = SearchClient.shared
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

## Build Configuration

### Debug Configuration

Create `Debug.xcconfig`:

```
// Debug settings
DEBUG_INFORMATION_FORMAT = dwarf-with-dsym
ENABLE_TESTABILITY = YES
GCC_OPTIMIZATION_LEVEL = 0
SWIFT_OPTIMIZATION_LEVEL = -Onone
SWIFT_ACTIVE_COMPILATION_CONDITIONS = DEBUG
```

### Release Configuration

Create `Release.xcconfig`:

```
// Release settings
DEBUG_INFORMATION_FORMAT = dwarf-with-dsym
ENABLE_TESTABILITY = NO
GCC_OPTIMIZATION_LEVEL = s
SWIFT_OPTIMIZATION_LEVEL = -O
SWIFT_COMPILATION_MODE = wholemodule
```

## Testing Installation

Create `SearchClientTests.swift`:

```swift
import XCTest
@testable import YourApp

final class SearchClientTests: XCTestCase {
    var searchClient: SearchClient!

    override func setUp() {
        super.setUp()
        searchClient = SearchClient.shared
    }

    func testSearchClientInitialization() {
        XCTAssertNotNil(searchClient)
    }

    func testSearch() {
        let expectation = self.expectation(description: "Search completion")

        searchClient.search(query: "test") { result in
            switch result {
            case .success(let response):
                XCTAssertNotNil(response)
                XCTAssertGreaterThanOrEqual(response.hits.count, 0)
            case .failure(let error):
                XCTFail("Search failed: \(error.localizedDescription)")
            }
            expectation.fulfill()
        }

        waitForExpectations(timeout: 10, handler: nil)
    }

    func testSuggestions() {
        let expectation = self.expectation(description: "Suggestions completion")

        searchClient.getSuggestions(query: "test") { result in
            switch result {
            case .success(let suggestions):
                XCTAssertNotNil(suggestions)
            case .failure(let error):
                XCTFail("Suggestions failed: \(error.localizedDescription)")
            }
            expectation.fulfill()
        }

        waitForExpectations(timeout: 10, handler: nil)
    }
}
```

Run tests:
```bash
# Command line
xcodebuild test -scheme YourApp -destination 'platform=iOS Simulator,name=iPhone 15 Pro'

# Or in Xcode: Cmd + U
```

## Troubleshooting

### Common Issues

**Build Errors:**
```bash
# Clean build folder
xcodebuild clean -workspace YourApp.xcworkspace -scheme YourApp

# Clean derived data
rm -rf ~/Library/Developer/Xcode/DerivedData

# Reinstall pods
pod deintegrate
pod install
```

**CocoaPods Issues:**
```bash
# Update CocoaPods
sudo gem install cocoapods

# Clear cache
pod cache clean --all
pod deintegrate
pod install --repo-update
```

**Signing Issues:**
1. Select project in Xcode
2. Select target
3. Go to **Signing & Capabilities**
4. Enable **Automatically manage signing**
5. Select your team

**Network Errors:**
- Check API credentials
- Verify Info.plist network settings
- Test with curl:
  ```bash
  curl -X POST https://api.search.com/search \
    -H "X-API-Key: YOUR_API_KEY" \
    -d '{"query": "test"}'
  ```

## Next Steps

- [Swift Integration with SwiftUI](./swift.md)
- [UIKit Components](./uikit.md)
