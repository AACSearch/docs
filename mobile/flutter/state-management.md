# Flutter State Management Patterns

Comprehensive guide to implementing search with Provider, Riverpod, and Bloc state management patterns.

## Provider Pattern

### Setup

Add to `pubspec.yaml`:

```yaml
dependencies:
  provider: ^6.1.0
```

### SearchProvider Implementation

```dart
import 'package:flutter/foundation.dart';
import '../models/search_result.dart';
import '../models/search_state.dart';
import '../services/search_service.dart';

class SearchProvider with ChangeNotifier {
  final SearchService _searchService;

  SearchState _state = const SearchState();
  SearchState get state => _state;

  String get query => _state.query;
  List<SearchResult> get results => _state.results;
  bool get isLoading => _state.isLoading;
  String? get error => _state.error;
  bool get hasMore => _state.hasMore;

  SearchProvider(this._searchService);

  Future<void> search(String query) async {
    if (query.isEmpty) {
      clear();
      return;
    }

    _state = _state.copyWith(
      query: query,
      isLoading: true,
      error: null,
    );
    notifyListeners();

    try {
      final response = await _searchService.search(query);
      final results = response.hits
          .map((hit) => SearchResult.fromJson(hit))
          .toList();

      _state = _state.copyWith(
        results: results,
        isLoading: false,
        totalResults: response.nbHits,
        hasMore: results.length < response.nbHits,
      );
      notifyListeners();
    } catch (e) {
      _state = _state.copyWith(
        isLoading: false,
        error: e.toString(),
      );
      notifyListeners();
    }
  }

  Future<void> loadMore() async {
    if (_state.isLoading || !_state.hasMore) return;

    _state = _state.copyWith(isLoading: true);
    notifyListeners();

    try {
      final nextPage = _state.page + 1;
      final response = await _searchService.search(
        _state.query,
        parameters: {'page': nextPage},
      );

      final newResults = response.hits
          .map((hit) => SearchResult.fromJson(hit))
          .toList();

      _state = _state.copyWith(
        results: [..._state.results, ...newResults],
        isLoading: false,
        page: nextPage,
        hasMore: (_state.results.length + newResults.length) <
            response.nbHits,
      );
      notifyListeners();
    } catch (e) {
      _state = _state.copyWith(
        isLoading: false,
        error: e.toString(),
      );
      notifyListeners();
    }
  }

  void clear() {
    _state = const SearchState();
    notifyListeners();
  }

  @override
  void dispose() {
    super.dispose();
  }
}
```

### Provider Usage

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(
    MultiProvider(
      providers: [
        Provider<SearchService>(
          create: (_) => SearchService(),
        ),
        ChangeNotifierProvider<SearchProvider>(
          create: (context) => SearchProvider(
            context.read<SearchService>(),
          ),
        ),
      ],
      child: const MyApp(),
    ),
  );
}

class SearchScreen extends StatelessWidget {
  const SearchScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Search')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: TextField(
              onSubmitted: (query) {
                context.read<SearchProvider>().search(query);
              },
              decoration: const InputDecoration(
                hintText: 'Search...',
                prefixIcon: Icon(Icons.search),
              ),
            ),
          ),
          Expanded(
            child: Consumer<SearchProvider>(
              builder: (context, searchProvider, child) {
                if (searchProvider.isLoading && searchProvider.results.isEmpty) {
                  return const Center(child: CircularProgressIndicator());
                }

                if (searchProvider.error != null) {
                  return Center(
                    child: Text('Error: ${searchProvider.error}'),
                  );
                }

                if (searchProvider.results.isEmpty) {
                  return const Center(child: Text('No results'));
                }

                return ListView.builder(
                  itemCount: searchProvider.results.length,
                  itemBuilder: (context, index) {
                    final result = searchProvider.results[index];
                    return ListTile(
                      title: Text(result.title),
                      subtitle: Text('\$${result.price}'),
                    );
                  },
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

## Riverpod Pattern

### Setup

Add to `pubspec.yaml`:

```yaml
dependencies:
  flutter_riverpod: ^2.4.0
```

### Riverpod Providers

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../models/search_result.dart';
import '../models/search_state.dart';
import '../services/search_service.dart';

// Service provider
final searchServiceProvider = Provider<SearchService>((ref) {
  return SearchService();
});

// Search state notifier
class SearchNotifier extends StateNotifier<SearchState> {
  final SearchService _searchService;

  SearchNotifier(this._searchService) : super(const SearchState());

  Future<void> search(String query) async {
    if (query.isEmpty) {
      state = const SearchState();
      return;
    }

    state = state.copyWith(
      query: query,
      isLoading: true,
      error: null,
    );

    try {
      final response = await _searchService.search(query);
      final results = response.hits
          .map((hit) => SearchResult.fromJson(hit))
          .toList();

      state = state.copyWith(
        results: results,
        isLoading: false,
        totalResults: response.nbHits,
        hasMore: results.length < response.nbHits,
      );
    } catch (e, stackTrace) {
      state = state.copyWith(
        isLoading: false,
        error: e.toString(),
      );
    }
  }

  Future<void> loadMore() async {
    if (state.isLoading || !state.hasMore) return;

    state = state.copyWith(isLoading: true);

    try {
      final nextPage = state.page + 1;
      final response = await _searchService.search(
        state.query,
        parameters: {'page': nextPage},
      );

      final newResults = response.hits
          .map((hit) => SearchResult.fromJson(hit))
          .toList();

      state = state.copyWith(
        results: [...state.results, ...newResults],
        isLoading: false,
        page: nextPage,
        hasMore: (state.results.length + newResults.length) <
            response.nbHits,
      );
    } catch (e) {
      state = state.copyWith(
        isLoading: false,
        error: e.toString(),
      );
    }
  }

  void clear() {
    state = const SearchState();
  }
}

// Search state provider
final searchProvider = StateNotifierProvider<SearchNotifier, SearchState>((ref) {
  final searchService = ref.watch(searchServiceProvider);
  return SearchNotifier(searchService);
});

// Async search provider (alternative approach)
final asyncSearchProvider = FutureProvider.family<List<SearchResult>, String>(
  (ref, query) async {
    if (query.isEmpty) return [];

    final searchService = ref.watch(searchServiceProvider);
    final response = await searchService.search(query);

    return response.hits
        .map((hit) => SearchResult.fromJson(hit))
        .toList();
  },
);

// Search suggestions provider
final searchSuggestionsProvider = FutureProvider.family<List<String>, String>(
  (ref, query) async {
    if (query.isEmpty) return [];

    final searchService = ref.watch(searchServiceProvider);
    final suggestions = await searchService.getSuggestions(query);

    return suggestions.map((s) => s.query).toList();
  },
);
```

### Riverpod Usage

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  runApp(
    const ProviderScope(
      child: MyApp(),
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

class SearchScreen extends ConsumerWidget {
  const SearchScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final searchState = ref.watch(searchProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Search')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: TextField(
              onSubmitted: (query) {
                ref.read(searchProvider.notifier).search(query);
              },
              decoration: const InputDecoration(
                hintText: 'Search...',
                prefixIcon: Icon(Icons.search),
              ),
            ),
          ),
          Expanded(
            child: _buildSearchResults(searchState, ref),
          ),
        ],
      ),
    );
  }

  Widget _buildSearchResults(SearchState state, WidgetRef ref) {
    if (state.isLoading && state.results.isEmpty) {
      return const Center(child: CircularProgressIndicator());
    }

    if (state.error != null) {
      return Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Error: ${state.error}'),
            ElevatedButton(
              onPressed: () {
                ref.read(searchProvider.notifier).search(state.query);
              },
              child: const Text('Retry'),
            ),
          ],
        ),
      );
    }

    if (state.results.isEmpty) {
      return const Center(child: Text('No results'));
    }

    return ListView.builder(
      itemCount: state.results.length + (state.hasMore ? 1 : 0),
      itemBuilder: (context, index) {
        if (index == state.results.length) {
          ref.read(searchProvider.notifier).loadMore();
          return const Center(
            child: Padding(
              padding: EdgeInsets.all(16),
              child: CircularProgressIndicator(),
            ),
          );
        }

        final result = state.results[index];
        return ListTile(
          title: Text(result.title),
          subtitle: Text('\$${result.price.toStringAsFixed(2)}'),
          onTap: () {
            // Navigate to detail
          },
        );
      },
    );
  }
}

// Using async provider
class AsyncSearchScreen extends ConsumerWidget {
  const AsyncSearchScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final query = useState('');

    return Scaffold(
      appBar: AppBar(title: const Text('Search')),
      body: Column(
        children: [
          TextField(
            onSubmitted: (value) => query.value = value,
          ),
          Expanded(
            child: ref.watch(asyncSearchProvider(query.value)).when(
                  data: (results) {
                    if (results.isEmpty) {
                      return const Center(child: Text('No results'));
                    }
                    return ListView.builder(
                      itemCount: results.length,
                      itemBuilder: (context, index) {
                        final result = results[index];
                        return ListTile(
                          title: Text(result.title),
                          subtitle: Text('\$${result.price}'),
                        );
                      },
                    );
                  },
                  loading: () => const Center(
                    child: CircularProgressIndicator(),
                  ),
                  error: (error, stack) => Center(
                    child: Text('Error: $error'),
                  ),
                ),
          ),
        ],
      ),
    );
  }
}
```

## Bloc Pattern

### Setup

Add to `pubspec.yaml`:

```yaml
dependencies:
  flutter_bloc: ^8.1.3
  equatable: ^2.0.5
```

### Search Events

```dart
import 'package:equatable/equatable.dart';

abstract class SearchEvent extends Equatable {
  const SearchEvent();

  @override
  List<Object?> get props => [];
}

class SearchQueryChanged extends SearchEvent {
  final String query;

  const SearchQueryChanged(this.query);

  @override
  List<Object?> get props => [query];
}

class SearchLoadMore extends SearchEvent {
  const SearchLoadMore();
}

class SearchClear extends SearchEvent {
  const SearchClear();
}

class SearchRefresh extends SearchEvent {
  const SearchRefresh();
}
```

### Search States

```dart
import 'package:equatable/equatable.dart';
import '../models/search_result.dart';

abstract class SearchState extends Equatable {
  const SearchState();

  @override
  List<Object?> get props => [];
}

class SearchInitial extends SearchState {
  const SearchInitial();
}

class SearchLoading extends SearchState {
  final String query;

  const SearchLoading(this.query);

  @override
  List<Object?> get props => [query];
}

class SearchSuccess extends SearchState {
  final String query;
  final List<SearchResult> results;
  final int totalResults;
  final int page;
  final bool hasMore;

  const SearchSuccess({
    required this.query,
    required this.results,
    required this.totalResults,
    this.page = 0,
    this.hasMore = false,
  });

  @override
  List<Object?> get props => [query, results, totalResults, page, hasMore];

  SearchSuccess copyWith({
    String? query,
    List<SearchResult>? results,
    int? totalResults,
    int? page,
    bool? hasMore,
  }) {
    return SearchSuccess(
      query: query ?? this.query,
      results: results ?? this.results,
      totalResults: totalResults ?? this.totalResults,
      page: page ?? this.page,
      hasMore: hasMore ?? this.hasMore,
    );
  }
}

class SearchLoadingMore extends SearchSuccess {
  const SearchLoadingMore({
    required super.query,
    required super.results,
    required super.totalResults,
    required super.page,
    required super.hasMore,
  });
}

class SearchError extends SearchState {
  final String message;
  final String? query;

  const SearchError(this.message, {this.query});

  @override
  List<Object?> get props => [message, query];
}
```

### Search Bloc

```dart
import 'package:flutter_bloc/flutter_bloc.dart';
import '../services/search_service.dart';
import '../models/search_result.dart';
import 'search_event.dart';
import 'search_state.dart';

class SearchBloc extends Bloc<SearchEvent, SearchState> {
  final SearchService _searchService;

  SearchBloc(this._searchService) : super(const SearchInitial()) {
    on<SearchQueryChanged>(_onQueryChanged);
    on<SearchLoadMore>(_onLoadMore);
    on<SearchClear>(_onClear);
    on<SearchRefresh>(_onRefresh);
  }

  Future<void> _onQueryChanged(
    SearchQueryChanged event,
    Emitter<SearchState> emit,
  ) async {
    final query = event.query.trim();

    if (query.isEmpty) {
      emit(const SearchInitial());
      return;
    }

    emit(SearchLoading(query));

    try {
      final response = await _searchService.search(query);
      final results = response.hits
          .map((hit) => SearchResult.fromJson(hit))
          .toList();

      emit(SearchSuccess(
        query: query,
        results: results,
        totalResults: response.nbHits,
        page: 0,
        hasMore: results.length < response.nbHits,
      ));
    } catch (e) {
      emit(SearchError(e.toString(), query: query));
    }
  }

  Future<void> _onLoadMore(
    SearchLoadMore event,
    Emitter<SearchState> emit,
  ) async {
    final currentState = state;
    if (currentState is! SearchSuccess || !currentState.hasMore) {
      return;
    }

    emit(SearchLoadingMore(
      query: currentState.query,
      results: currentState.results,
      totalResults: currentState.totalResults,
      page: currentState.page,
      hasMore: currentState.hasMore,
    ));

    try {
      final nextPage = currentState.page + 1;
      final response = await _searchService.search(
        currentState.query,
        parameters: {'page': nextPage},
      );

      final newResults = response.hits
          .map((hit) => SearchResult.fromJson(hit))
          .toList();

      final allResults = [...currentState.results, ...newResults];

      emit(SearchSuccess(
        query: currentState.query,
        results: allResults,
        totalResults: response.nbHits,
        page: nextPage,
        hasMore: allResults.length < response.nbHits,
      ));
    } catch (e) {
      emit(SearchError(
        e.toString(),
        query: currentState.query,
      ));
    }
  }

  void _onClear(SearchClear event, Emitter<SearchState> emit) {
    emit(const SearchInitial());
  }

  Future<void> _onRefresh(
    SearchRefresh event,
    Emitter<SearchState> emit,
  ) async {
    final currentState = state;
    if (currentState is SearchSuccess) {
      add(SearchQueryChanged(currentState.query));
    }
  }

  @override
  Future<void> close() {
    return super.close();
  }
}
```

### Bloc Usage

```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

void main() {
  runApp(
    RepositoryProvider(
      create: (context) => SearchService(),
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
      home: BlocProvider(
        create: (context) => SearchBloc(
          context.read<SearchService>(),
        ),
        child: const SearchScreen(),
      ),
    );
  }
}

class SearchScreen extends StatelessWidget {
  const SearchScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Search')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: TextField(
              onSubmitted: (query) {
                context.read<SearchBloc>().add(SearchQueryChanged(query));
              },
              decoration: InputDecoration(
                hintText: 'Search...',
                prefixIcon: const Icon(Icons.search),
                suffixIcon: IconButton(
                  icon: const Icon(Icons.clear),
                  onPressed: () {
                    context.read<SearchBloc>().add(const SearchClear());
                  },
                ),
              ),
            ),
          ),
          Expanded(
            child: BlocBuilder<SearchBloc, SearchState>(
              builder: (context, state) {
                if (state is SearchInitial) {
                  return const Center(
                    child: Text('Start searching'),
                  );
                }

                if (state is SearchLoading) {
                  return const Center(
                    child: CircularProgressIndicator(),
                  );
                }

                if (state is SearchError) {
                  return Center(
                    child: Column(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        Text('Error: ${state.message}'),
                        ElevatedButton(
                          onPressed: () {
                            context.read<SearchBloc>().add(
                                  const SearchRefresh(),
                                );
                          },
                          child: const Text('Retry'),
                        ),
                      ],
                    ),
                  );
                }

                if (state is SearchSuccess) {
                  if (state.results.isEmpty) {
                    return const Center(child: Text('No results'));
                  }

                  return RefreshIndicator(
                    onRefresh: () async {
                      context.read<SearchBloc>().add(const SearchRefresh());
                    },
                    child: ListView.builder(
                      itemCount: state.results.length +
                          (state.hasMore ? 1 : 0),
                      itemBuilder: (context, index) {
                        if (index == state.results.length) {
                          if (state is! SearchLoadingMore) {
                            context.read<SearchBloc>().add(
                                  const SearchLoadMore(),
                                );
                          }
                          return const Center(
                            child: Padding(
                              padding: EdgeInsets.all(16),
                              child: CircularProgressIndicator(),
                            ),
                          );
                        }

                        final result = state.results[index];
                        return ListTile(
                          title: Text(result.title),
                          subtitle: Text('\$${result.price}'),
                          onTap: () {
                            // Navigate to detail
                          },
                        );
                      },
                    ),
                  );
                }

                return const SizedBox.shrink();
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

## Comparison

| Feature | Provider | Riverpod | Bloc |
|---------|----------|----------|------|
| Learning Curve | Easy | Moderate | Steep |
| Boilerplate | Low | Low | High |
| Testing | Good | Excellent | Excellent |
| Dev Tools | Basic | Good | Excellent |
| Type Safety | Good | Excellent | Good |
| Performance | Good | Excellent | Excellent |
| Best For | Simple apps | Modern apps | Complex apps |

## Next Steps

- [Flutter Widgets](./widgets.md)
- [Flutter Setup](./setup.md)
