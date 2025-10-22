# Swift Integration with SwiftUI

Complete guide to building search interfaces with SwiftUI, including modern async/await patterns and Combine framework integration.

## SwiftUI Search Components

### SearchBar View

```swift
import SwiftUI

struct SearchBar: View {
    @Binding var text: String
    @State private var isEditing = false

    var placeholder: String = "Search..."
    var onSubmit: ((String) -> Void)?
    var onClear: (() -> Void)?

    var body: some View {
        HStack {
            HStack {
                Image(systemName: "magnifyingglass")
                    .foregroundColor(.gray)

                TextField(placeholder, text: $text)
                    .textFieldStyle(.plain)
                    .autocapitalization(.none)
                    .autocorrectionDisabled()
                    .onSubmit {
                        onSubmit?(text)
                    }

                if !text.isEmpty {
                    Button(action: {
                        text = ""
                        onClear?()
                    }) {
                        Image(systemName: "xmark.circle.fill")
                            .foregroundColor(.gray)
                    }
                }
            }
            .padding(8)
            .background(Color(.systemGray6))
            .cornerRadius(10)

            if isEditing {
                Button("Cancel") {
                    text = ""
                    isEditing = false
                    hideKeyboard()
                }
                .transition(.move(edge: .trailing))
            }
        }
        .padding(.horizontal)
        .animation(.default, value: isEditing)
        .onTapGesture {
            isEditing = true
        }
    }

    private func hideKeyboard() {
        UIApplication.shared.sendAction(
            #selector(UIResponder.resignFirstResponder),
            to: nil,
            from: nil,
            for: nil
        )
    }
}
```

### SearchBar with Suggestions

```swift
import SwiftUI

struct SearchBarWithSuggestions: View {
    @Binding var text: String
    @State private var suggestions: [String] = []
    @State private var showSuggestions = false

    var onSearch: (String) -> Void
    var getSuggestions: (String) async -> [String]

    var body: some View {
        VStack(alignment: .leading, spacing: 0) {
            SearchBar(
                text: $text,
                onSubmit: { query in
                    onSearch(query)
                    showSuggestions = false
                }
            )
            .onChange(of: text) { oldValue, newValue in
                Task {
                    await loadSuggestions(for: newValue)
                }
            }

            if showSuggestions && !suggestions.isEmpty {
                ScrollView {
                    LazyVStack(alignment: .leading, spacing: 0) {
                        ForEach(suggestions, id: \.self) { suggestion in
                            Button(action: {
                                text = suggestion
                                onSearch(suggestion)
                                showSuggestions = false
                            }) {
                                HStack {
                                    Image(systemName: "clock")
                                        .foregroundColor(.gray)
                                    Text(suggestion)
                                        .foregroundColor(.primary)
                                    Spacer()
                                }
                                .padding()
                            }
                            Divider()
                        }
                    }
                }
                .frame(maxHeight: 200)
                .background(Color(.systemBackground))
                .cornerRadius(10)
                .shadow(radius: 5)
                .padding(.horizontal)
            }
        }
    }

    private func loadSuggestions(for query: String) async {
        guard !query.isEmpty else {
            suggestions = []
            showSuggestions = false
            return
        }

        suggestions = await getSuggestions(query)
        showSuggestions = !suggestions.isEmpty
    }
}
```

## Search View Model (MVVM)

### Using Modern Concurrency

```swift
import Foundation
import Combine

@MainActor
class SearchViewModel: ObservableObject {
    @Published var query = ""
    @Published var results: [SearchResult] = []
    @Published var isLoading = false
    @Published var error: Error?
    @Published var hasMore = false

    private let searchClient: SearchClient
    private var currentPage = 0
    private var searchTask: Task<Void, Never>?

    init(searchClient: SearchClient = .shared) {
        self.searchClient = searchClient
    }

    func search() async {
        guard !query.isEmpty else {
            results = []
            return
        }

        // Cancel previous search
        searchTask?.cancel()

        searchTask = Task {
            isLoading = true
            error = nil
            currentPage = 0

            do {
                let response = try await searchClient.search(query: query)

                // Check if task was cancelled
                guard !Task.isCancelled else { return }

                results = response.hits
                hasMore = response.hits.count < response.nbHits
                isLoading = false
            } catch {
                guard !Task.isCancelled else { return }

                self.error = error
                isLoading = false
            }
        }
    }

    func loadMore() async {
        guard !isLoading && hasMore else { return }

        isLoading = true
        currentPage += 1

        do {
            let response = try await searchClient.search(
                query: query,
                parameters: ["page": currentPage]
            )

            results.append(contentsOf: response.hits)
            hasMore = results.count < response.nbHits
            isLoading = false
        } catch {
            self.error = error
            isLoading = false
        }
    }

    func clear() {
        searchTask?.cancel()
        query = ""
        results = []
        error = nil
        currentPage = 0
        hasMore = false
    }
}
```

### Using Combine

```swift
import Foundation
import Combine

class CombineSearchViewModel: ObservableObject {
    @Published var query = ""
    @Published var results: [SearchResult] = []
    @Published var isLoading = false
    @Published var error: Error?

    private let searchClient: SearchClient
    private var cancellables = Set<AnyCancellable>()

    init(searchClient: SearchClient = .shared) {
        self.searchClient = searchClient
        setupSearchPublisher()
    }

    private func setupSearchPublisher() {
        $query
            .debounce(for: .milliseconds(300), scheduler: DispatchQueue.main)
            .removeDuplicates()
            .sink { [weak self] query in
                guard let self = self else { return }

                if query.isEmpty {
                    self.results = []
                    return
                }

                self.performSearch(query: query)
            }
            .store(in: &cancellables)
    }

    private func performSearch(query: String) {
        isLoading = true
        error = nil

        searchClient.searchPublisher(query: query)
            .receive(on: DispatchQueue.main)
            .sink(
                receiveCompletion: { [weak self] completion in
                    self?.isLoading = false

                    if case .failure(let error) = completion {
                        self?.error = error
                    }
                },
                receiveValue: { [weak self] response in
                    self?.results = response.hits
                }
            )
            .store(in: &cancellables)
    }
}
```

## Search Results Views

### Grid View

```swift
import SwiftUI

struct SearchResultsGrid: View {
    let results: [SearchResult]
    var onLoadMore: (() -> Void)?

    private let columns = [
        GridItem(.flexible(), spacing: 16),
        GridItem(.flexible(), spacing: 16)
    ]

    var body: some View {
        ScrollView {
            LazyVGrid(columns: columns, spacing: 16) {
                ForEach(results) { result in
                    SearchResultCard(result: result)
                        .onAppear {
                            if result.id == results.last?.id {
                                onLoadMore?()
                            }
                        }
                }
            }
            .padding()
        }
    }
}

struct SearchResultCard: View {
    let result: SearchResult

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            AsyncImage(url: URL(string: result.image)) { phase in
                switch phase {
                case .empty:
                    ProgressView()
                        .frame(height: 150)
                case .success(let image):
                    image
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                        .frame(height: 150)
                        .clipped()
                case .failure:
                    Image(systemName: "photo")
                        .frame(height: 150)
                @unknown default:
                    EmptyView()
                }
            }
            .background(Color.gray.opacity(0.1))
            .cornerRadius(12)

            VStack(alignment: .leading, spacing: 4) {
                Text(result.title)
                    .font(.subheadline)
                    .fontWeight(.semibold)
                    .lineLimit(2)

                Text("$\(result.price, specifier: "%.2f")")
                    .font(.headline)
                    .foregroundColor(.blue)

                if let rating = result.rating {
                    HStack(spacing: 4) {
                        Image(systemName: "star.fill")
                            .foregroundColor(.yellow)
                            .font(.caption)
                        Text(String(format: "%.1f", rating))
                            .font(.caption)
                            .foregroundColor(.secondary)
                    }
                }
            }
            .padding(.horizontal, 4)
        }
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(radius: 2)
    }
}
```

### List View

```swift
struct SearchResultsList: View {
    let results: [SearchResult]
    var onLoadMore: (() -> Void)?

    var body: some View {
        List {
            ForEach(results) { result in
                SearchResultRow(result: result)
                    .onAppear {
                        if result.id == results.last?.id {
                            onLoadMore?()
                        }
                    }
            }
        }
        .listStyle(.plain)
    }
}

struct SearchResultRow: View {
    let result: SearchResult

    var body: some View {
        HStack(spacing: 12) {
            AsyncImage(url: URL(string: result.image)) { phase in
                switch phase {
                case .success(let image):
                    image
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                case .empty:
                    ProgressView()
                case .failure:
                    Image(systemName: "photo")
                @unknown default:
                    EmptyView()
                }
            }
            .frame(width: 80, height: 80)
            .background(Color.gray.opacity(0.1))
            .cornerRadius(8)

            VStack(alignment: .leading, spacing: 4) {
                Text(result.title)
                    .font(.headline)
                    .lineLimit(2)

                Text(result.description)
                    .font(.subheadline)
                    .foregroundColor(.secondary)
                    .lineLimit(2)

                HStack {
                    Text("$\(result.price, specifier: "%.2f")")
                        .font(.title3)
                        .fontWeight(.bold)
                        .foregroundColor(.blue)

                    Spacer()

                    if result.inStock {
                        Text("In Stock")
                            .font(.caption)
                            .fontWeight(.semibold)
                            .foregroundColor(.white)
                            .padding(.horizontal, 8)
                            .padding(.vertical, 4)
                            .background(Color.green)
                            .cornerRadius(4)
                    } else {
                        Text("Out of Stock")
                            .font(.caption)
                            .fontWeight(.semibold)
                            .foregroundColor(.white)
                            .padding(.horizontal, 8)
                            .padding(.vertical, 4)
                            .background(Color.red)
                            .cornerRadius(4)
                    }
                }
            }
        }
        .padding(.vertical, 8)
    }
}
```

## Filters View

```swift
import SwiftUI

struct FiltersView: View {
    @Binding var selectedCategories: Set<String>
    @Binding var priceRange: ClosedRange<Double>
    @Binding var minRating: Double

    let categories: [String]
    var onApply: () -> Void

    var body: some View {
        NavigationView {
            Form {
                Section(header: Text("Categories")) {
                    ForEach(categories, id: \.self) { category in
                        Toggle(category, isOn: Binding(
                            get: { selectedCategories.contains(category) },
                            set: { isSelected in
                                if isSelected {
                                    selectedCategories.insert(category)
                                } else {
                                    selectedCategories.remove(category)
                                }
                            }
                        ))
                    }
                }

                Section(header: Text("Price Range")) {
                    VStack {
                        HStack {
                            Text("$\(priceRange.lowerBound, specifier: "%.0f")")
                            Spacer()
                            Text("$\(priceRange.upperBound, specifier: "%.0f")")
                        }
                        .font(.caption)

                        // Custom range slider would go here
                        // For simplicity, using two sliders
                    }
                }

                Section(header: Text("Minimum Rating")) {
                    HStack {
                        Text("\(minRating, specifier: "%.1f")")
                        Slider(value: $minRating, in: 0...5, step: 0.5)
                        Image(systemName: "star.fill")
                            .foregroundColor(.yellow)
                    }
                }
            }
            .navigationTitle("Filters")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .cancellationAction) {
                    Button("Reset") {
                        selectedCategories.removeAll()
                        priceRange = 0...1000
                        minRating = 0
                    }
                }
                ToolbarItem(placement: .confirmationAction) {
                    Button("Apply") {
                        onApply()
                    }
                }
            }
        }
    }
}
```

## Complete Search Screen Example

```swift
import SwiftUI

struct SearchScreen: View {
    @StateObject private var viewModel = SearchViewModel()
    @State private var showFilters = false
    @State private var viewMode: ViewMode = .grid

    enum ViewMode {
        case grid, list
    }

    var body: some View {
        NavigationView {
            VStack(spacing: 0) {
                SearchBarWithSuggestions(
                    text: $viewModel.query,
                    onSearch: { query in
                        Task {
                            await viewModel.search()
                        }
                    },
                    getSuggestions: { query in
                        await SearchClient.shared.getSuggestions(query: query)
                    }
                )
                .padding(.vertical)

                HStack {
                    Button(action: { showFilters.toggle() }) {
                        Label("Filters", systemImage: "line.3.horizontal.decrease.circle")
                    }

                    Spacer()

                    Picker("View Mode", selection: $viewMode) {
                        Image(systemName: "square.grid.2x2")
                            .tag(ViewMode.grid)
                        Image(systemName: "list.bullet")
                            .tag(ViewMode.list)
                    }
                    .pickerStyle(.segmented)
                    .frame(width: 120)
                }
                .padding(.horizontal)
                .padding(.bottom, 8)

                if viewModel.isLoading && viewModel.results.isEmpty {
                    Spacer()
                    ProgressView()
                    Spacer()
                } else if let error = viewModel.error {
                    Spacer()
                    VStack(spacing: 16) {
                        Image(systemName: "exclamationmark.triangle")
                            .font(.largeTitle)
                            .foregroundColor(.red)
                        Text("Error: \(error.localizedDescription)")
                            .multilineTextAlignment(.center)
                        Button("Retry") {
                            Task {
                                await viewModel.search()
                            }
                        }
                    }
                    .padding()
                    Spacer()
                } else if viewModel.results.isEmpty && !viewModel.query.isEmpty {
                    Spacer()
                    VStack(spacing: 16) {
                        Image(systemName: "magnifyingglass")
                            .font(.largeTitle)
                            .foregroundColor(.gray)
                        Text("No results found for \"\(viewModel.query)\"")
                            .multilineTextAlignment(.center)
                    }
                    Spacer()
                } else if viewModel.results.isEmpty {
                    Spacer()
                    VStack(spacing: 16) {
                        Image(systemName: "magnifyingglass")
                            .font(.largeTitle)
                            .foregroundColor(.gray)
                        Text("Start searching")
                    }
                    Spacer()
                } else {
                    if viewMode == .grid {
                        SearchResultsGrid(
                            results: viewModel.results,
                            onLoadMore: {
                                Task {
                                    await viewModel.loadMore()
                                }
                            }
                        )
                    } else {
                        SearchResultsList(
                            results: viewModel.results,
                            onLoadMore: {
                                Task {
                                    await viewModel.loadMore()
                                }
                            }
                        )
                    }
                }
            }
            .navigationTitle("Search")
            .sheet(isPresented: $showFilters) {
                // FiltersView implementation
                Text("Filters")
            }
        }
    }
}
```

## SearchClient Extension for Async/Await

```swift
import Foundation

extension SearchClient {
    func search(
        query: String,
        parameters: [String: Any]? = nil
    ) async throws -> SearchResponse {
        try await withCheckedThrowingContinuation { continuation in
            search(query: query, parameters: parameters) { result in
                continuation.resume(with: result)
            }
        }
    }

    func getSuggestions(query: String) async throws -> [String] {
        try await withCheckedThrowingContinuation { continuation in
            getSuggestions(query: query) { result in
                continuation.resume(with: result)
            }
        }
    }
}
```

## SearchClient Extension for Combine

```swift
import Combine
import Foundation

extension SearchClient {
    func searchPublisher(
        query: String,
        parameters: [String: Any]? = nil
    ) -> AnyPublisher<SearchResponse, Error> {
        Future { promise in
            self.search(query: query, parameters: parameters) { result in
                promise(result)
            }
        }
        .eraseToAnyPublisher()
    }

    func suggestionsPublisher(
        query: String
    ) -> AnyPublisher<[String], Error> {
        Future { promise in
            self.getSuggestions(query: query) { result in
                promise(result)
            }
        }
        .eraseToAnyPublisher()
    }
}
```

## Complete App Example

```swift
import SwiftUI

@main
struct SearchApp: App {
    init() {
        do {
            try SearchConfig.validate()
        } catch {
            print("Configuration error: \(error.localizedDescription)")
        }

        _ = SearchClient.shared
    }

    var body: some Scene {
        WindowGroup {
            SearchScreen()
        }
    }
}
```

## Next Steps

- [UIKit Components](./uikit.md)
- [iOS Setup](./setup.md)
