# React Native Performance Optimization

Comprehensive guide to optimizing search performance in React Native applications for smooth 60 FPS user experience.

## Overview

Mobile performance optimization is critical for providing excellent user experience. This guide covers techniques to optimize search functionality for mobile devices.

## List Rendering Optimization

### Optimized FlatList Implementation

```javascript
import React, { useCallback, useMemo } from 'react';
import { FlatList, View, Text, Image, StyleSheet } from 'react-native';

const ITEM_HEIGHT = 100;

export default function OptimizedSearchList({ data, onItemPress }) {
  // Memoize render item to prevent unnecessary re-renders
  const renderItem = useCallback(
    ({ item }) => <SearchResultItem item={item} onPress={onItemPress} />,
    [onItemPress]
  );

  // Memoize key extractor
  const keyExtractor = useCallback((item) => item.objectID, []);

  // Optimize item layout calculation
  const getItemLayout = useCallback(
    (data, index) => ({
      length: ITEM_HEIGHT,
      offset: ITEM_HEIGHT * index,
      index,
    }),
    []
  );

  return (
    <FlatList
      data={data}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      getItemLayout={getItemLayout}
      removeClippedSubviews={true}
      maxToRenderPerBatch={10}
      updateCellsBatchingPeriod={50}
      initialNumToRender={10}
      windowSize={10}
      // Performance optimizations
      disableVirtualization={false}
      legacyImplementation={false}
    />
  );
}

// Memoized search result item
const SearchResultItem = React.memo(
  ({ item, onPress }) => {
    return (
      <View style={styles.item}>
        <Image
          source={{ uri: item.image }}
          style={styles.image}
          resizeMode="cover"
        />
        <View style={styles.content}>
          <Text style={styles.title} numberOfLines={2}>
            {item.title}
          </Text>
          <Text style={styles.price}>${item.price.toFixed(2)}</Text>
        </View>
      </View>
    );
  },
  (prevProps, nextProps) => {
    // Custom comparison to prevent unnecessary re-renders
    return (
      prevProps.item.objectID === nextProps.item.objectID &&
      prevProps.item.price === nextProps.item.price
    );
  }
);

const styles = StyleSheet.create({
  item: {
    flexDirection: 'row',
    height: ITEM_HEIGHT,
    padding: 12,
    backgroundColor: '#fff',
    marginBottom: 8,
  },
  image: {
    width: 76,
    height: 76,
    borderRadius: 8,
  },
  content: {
    flex: 1,
    marginLeft: 12,
    justifyContent: 'space-between',
  },
  title: {
    fontSize: 16,
    fontWeight: '600',
    color: '#333',
  },
  price: {
    fontSize: 18,
    fontWeight: '700',
    color: '#007AFF',
  },
});
```

### RecyclerListView for Better Performance

```javascript
import React from 'react';
import { View, Text, Dimensions } from 'react-native';
import { RecyclerListView, DataProvider, LayoutProvider } from 'recyclerlistview';

const { width } = Dimensions.get('window');

export default class RecyclerSearchList extends React.Component {
  constructor(props) {
    super(props);

    // Create data provider
    this.dataProvider = new DataProvider((r1, r2) => {
      return r1.objectID !== r2.objectID;
    });

    // Layout provider for item dimensions
    this.layoutProvider = new LayoutProvider(
      (index) => 0, // All items same type
      (type, dim) => {
        dim.width = width;
        dim.height = 100;
      }
    );

    this.state = {
      dataProvider: this.dataProvider.cloneWithRows(props.data),
    };
  }

  componentDidUpdate(prevProps) {
    if (prevProps.data !== this.props.data) {
      this.setState({
        dataProvider: this.dataProvider.cloneWithRows(this.props.data),
      });
    }
  }

  rowRenderer = (type, item) => {
    return (
      <View style={{ padding: 12 }}>
        <Text>{item.title}</Text>
        <Text>${item.price.toFixed(2)}</Text>
      </View>
    );
  };

  render() {
    return (
      <RecyclerListView
        dataProvider={this.state.dataProvider}
        layoutProvider={this.layoutProvider}
        rowRenderer={this.rowRenderer}
      />
    );
  }
}
```

## Search Debouncing and Throttling

### Debounced Search Hook

```javascript
import { useState, useEffect, useRef } from 'react';

export function useDebouncedSearch(searchFn, delay = 300) {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isSearching, setIsSearching] = useState(false);
  const timeoutRef = useRef(null);

  useEffect(() => {
    // Clear previous timeout
    if (timeoutRef.current) {
      clearTimeout(timeoutRef.current);
    }

    if (!query) {
      setResults([]);
      setIsSearching(false);
      return;
    }

    setIsSearching(true);

    // Set new timeout
    timeoutRef.current = setTimeout(async () => {
      try {
        const searchResults = await searchFn(query);
        setResults(searchResults);
      } catch (error) {
        console.error('Search error:', error);
      } finally {
        setIsSearching(false);
      }
    }, delay);

    // Cleanup
    return () => {
      if (timeoutRef.current) {
        clearTimeout(timeoutRef.current);
      }
    };
  }, [query, searchFn, delay]);

  return {
    query,
    setQuery,
    results,
    isSearching,
  };
}

// Usage
function SearchComponent() {
  const searchFn = async (query) => {
    const response = await fetch(`/api/search?q=${query}`);
    return response.json();
  };

  const { query, setQuery, results, isSearching } = useDebouncedSearch(
    searchFn,
    300
  );

  return (
    <View>
      <TextInput value={query} onChangeText={setQuery} />
      {isSearching && <ActivityIndicator />}
      <FlatList data={results} />
    </View>
  );
}
```

### Throttled Scroll Handler

```javascript
import { useRef, useCallback } from 'react';

export function useThrottledScroll(callback, delay = 100) {
  const lastRun = useRef(Date.now());

  return useCallback(
    (event) => {
      const now = Date.now();

      if (now - lastRun.current >= delay) {
        callback(event);
        lastRun.current = now;
      }
    },
    [callback, delay]
  );
}

// Usage
function SearchResults() {
  const handleScroll = useThrottledScroll((event) => {
    const { contentOffset } = event.nativeEvent;
    console.log('Scroll position:', contentOffset.y);
  }, 100);

  return (
    <FlatList
      data={results}
      onScroll={handleScroll}
      scrollEventThrottle={16}
    />
  );
}
```

## Image Optimization

### Optimized Image Component

```javascript
import React from 'react';
import FastImage from 'react-native-fast-image';

export default function OptimizedSearchImage({ uri, style }) {
  return (
    <FastImage
      source={{
        uri,
        priority: FastImage.priority.normal,
        cache: FastImage.cacheControl.immutable,
      }}
      style={style}
      resizeMode={FastImage.resizeMode.cover}
    />
  );
}

// Install fast-image
// npm install react-native-fast-image
```

### Progressive Image Loading

```javascript
import React, { useState } from 'react';
import { View, Image, StyleSheet, ActivityIndicator } from 'react-native';

export default function ProgressiveImage({ source, style, thumbnail }) {
  const [loading, setLoading] = useState(true);
  const [thumbnailLoaded, setThumbnailLoaded] = useState(false);

  return (
    <View style={[styles.container, style]}>
      {/* Thumbnail */}
      {thumbnail && (
        <Image
          source={{ uri: thumbnail }}
          style={[styles.image, StyleSheet.absoluteFill]}
          onLoad={() => setThumbnailLoaded(true)}
          blurRadius={1}
        />
      )}

      {/* Full image */}
      <Image
        source={source}
        style={[
          styles.image,
          StyleSheet.absoluteFill,
          { opacity: loading ? 0 : 1 },
        ]}
        onLoad={() => setLoading(false)}
      />

      {/* Loading indicator */}
      {loading && !thumbnailLoaded && (
        <View style={[StyleSheet.absoluteFill, styles.loading]}>
          <ActivityIndicator color="#007AFF" />
        </View>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    backgroundColor: '#f5f5f5',
  },
  image: {
    width: '100%',
    height: '100%',
  },
  loading: {
    justifyContent: 'center',
    alignItems: 'center',
  },
});
```

## Request Batching and Caching

### Search Request Manager

```javascript
class SearchRequestManager {
  constructor() {
    this.cache = new Map();
    this.pendingRequests = new Map();
    this.cacheMaxAge = 5 * 60 * 1000; // 5 minutes
  }

  async search(query, options = {}) {
    const cacheKey = this.getCacheKey(query, options);

    // Return cached result if valid
    const cached = this.cache.get(cacheKey);
    if (cached && Date.now() - cached.timestamp < this.cacheMaxAge) {
      return cached.data;
    }

    // Return pending request if exists
    if (this.pendingRequests.has(cacheKey)) {
      return this.pendingRequests.get(cacheKey);
    }

    // Create new request
    const request = this.performSearch(query, options)
      .then((data) => {
        this.cache.set(cacheKey, {
          data,
          timestamp: Date.now(),
        });
        this.pendingRequests.delete(cacheKey);
        return data;
      })
      .catch((error) => {
        this.pendingRequests.delete(cacheKey);
        throw error;
      });

    this.pendingRequests.set(cacheKey, request);
    return request;
  }

  async performSearch(query, options) {
    const response = await fetch('/api/search', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ query, ...options }),
    });

    if (!response.ok) {
      throw new Error('Search failed');
    }

    return response.json();
  }

  getCacheKey(query, options) {
    return `${query}:${JSON.stringify(options)}`;
  }

  clearCache() {
    this.cache.clear();
  }

  clearOldCache() {
    const now = Date.now();
    for (const [key, value] of this.cache.entries()) {
      if (now - value.timestamp >= this.cacheMaxAge) {
        this.cache.delete(key);
      }
    }
  }
}

export default new SearchRequestManager();
```

## Memory Management

### Memory Leak Prevention

```javascript
import { useEffect, useRef } from 'react';

export function useIsMounted() {
  const isMounted = useRef(true);

  useEffect(() => {
    return () => {
      isMounted.current = false;
    };
  }, []);

  return isMounted;
}

// Usage in search hook
export function useSearch(query) {
  const [results, setResults] = useState([]);
  const isMounted = useIsMounted();

  useEffect(() => {
    const search = async () => {
      const data = await performSearch(query);

      // Only update state if component is still mounted
      if (isMounted.current) {
        setResults(data);
      }
    };

    search();
  }, [query, isMounted]);

  return results;
}
```

### Cleanup on Unmount

```javascript
export function useSearchWithCleanup(query) {
  const [results, setResults] = useState([]);
  const abortControllerRef = useRef(null);

  useEffect(() => {
    // Create abort controller for this request
    abortControllerRef.current = new AbortController();

    const search = async () => {
      try {
        const response = await fetch(`/api/search?q=${query}`, {
          signal: abortControllerRef.current.signal,
        });
        const data = await response.json();
        setResults(data);
      } catch (error) {
        if (error.name === 'AbortError') {
          console.log('Request aborted');
        } else {
          console.error('Search error:', error);
        }
      }
    };

    search();

    // Cleanup: abort request on unmount or query change
    return () => {
      if (abortControllerRef.current) {
        abortControllerRef.current.abort();
      }
    };
  }, [query]);

  return results;
}
```

## Performance Monitoring

### Performance Metrics Hook

```javascript
import { useEffect, useRef } from 'react';
import { InteractionManager } from 'react-native';

export function usePerformanceMetrics(componentName) {
  const mountTime = useRef(Date.now());

  useEffect(() => {
    // Measure time to interactive
    const interactionHandle = InteractionManager.runAfterInteractions(() => {
      const timeToInteractive = Date.now() - mountTime.current;
      console.log(`[Performance] ${componentName} TTI: ${timeToInteractive}ms`);

      // Send to analytics
      logPerformanceMetric({
        component: componentName,
        metric: 'time_to_interactive',
        value: timeToInteractive,
      });
    });

    return () => interactionHandle.cancel();
  }, [componentName]);
}

// Usage
function SearchScreen() {
  usePerformanceMetrics('SearchScreen');

  return <View>{/* ... */}</View>;
}
```

### Search Performance Tracker

```javascript
class SearchPerformanceTracker {
  constructor() {
    this.metrics = [];
  }

  startSearch(query) {
    return {
      query,
      startTime: Date.now(),
      endTime: null,
      resultCount: 0,
    };
  }

  endSearch(searchMetric, resultCount) {
    searchMetric.endTime = Date.now();
    searchMetric.resultCount = resultCount;

    const duration = searchMetric.endTime - searchMetric.startTime;

    this.metrics.push({
      ...searchMetric,
      duration,
    });

    console.log(`[Search Performance] ${query}: ${duration}ms`);

    // Keep only last 100 metrics
    if (this.metrics.length > 100) {
      this.metrics.shift();
    }

    return duration;
  }

  getAverageSearchTime() {
    if (this.metrics.length === 0) return 0;

    const total = this.metrics.reduce((sum, m) => sum + m.duration, 0);
    return total / this.metrics.length;
  }

  getSlowSearches(threshold = 1000) {
    return this.metrics.filter((m) => m.duration > threshold);
  }
}

export default new SearchPerformanceTracker();
```

## Hermes Engine Optimization

### Enable Hermes

Update `android/app/build.gradle`:

```gradle
project.ext.react = [
    enableHermes: true,  // Enable Hermes engine
]
```

Update `ios/Podfile`:

```ruby
use_react_native!(
  :path => config[:reactNativePath],
  :hermes_enabled => true
)
```

### Hermes-Specific Optimizations

```javascript
// Check if Hermes is enabled
const isHermesEnabled = () => {
  return typeof HermesInternal !== 'undefined';
};

// Use Hermes-specific features
if (isHermesEnabled()) {
  console.log('Running on Hermes engine');

  // Enable bytecode compilation for faster startup
  // This is done at build time automatically
}
```

## Complete Performance-Optimized Search Example

```javascript
import React, { useState, useCallback, useMemo } from 'react';
import {
  View,
  TextInput,
  FlatList,
  StyleSheet,
  InteractionManager,
} from 'react-native';
import { useDebouncedSearch } from '../hooks/useDebouncedSearch';
import { usePerformanceMetrics } from '../hooks/usePerformanceMetrics';
import SearchRequestManager from '../services/SearchRequestManager';
import OptimizedSearchImage from '../components/OptimizedSearchImage';

const ITEM_HEIGHT = 100;

export default function OptimizedSearchScreen() {
  usePerformanceMetrics('OptimizedSearchScreen');

  const searchFn = useCallback(
    (query) => SearchRequestManager.search(query),
    []
  );

  const { query, setQuery, results, isSearching } = useDebouncedSearch(
    searchFn,
    300
  );

  const renderItem = useCallback(({ item }) => (
    <SearchResultItem item={item} />
  ), []);

  const keyExtractor = useCallback((item) => item.objectID, []);

  const getItemLayout = useCallback(
    (data, index) => ({
      length: ITEM_HEIGHT,
      offset: ITEM_HEIGHT * index,
      index,
    }),
    []
  );

  return (
    <View style={styles.container}>
      <TextInput
        style={styles.input}
        value={query}
        onChangeText={setQuery}
        placeholder="Search..."
      />

      <FlatList
        data={results}
        renderItem={renderItem}
        keyExtractor={keyExtractor}
        getItemLayout={getItemLayout}
        removeClippedSubviews={true}
        maxToRenderPerBatch={10}
        updateCellsBatchingPeriod={50}
        initialNumToRender={10}
        windowSize={10}
      />
    </View>
  );
}

const SearchResultItem = React.memo(({ item }) => (
  <View style={styles.item}>
    <OptimizedSearchImage uri={item.image} style={styles.image} />
    <View style={styles.content}>
      <Text style={styles.title}>{item.title}</Text>
      <Text style={styles.price}>${item.price.toFixed(2)}</Text>
    </View>
  </View>
));

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f8f8f8',
  },
  input: {
    height: 45,
    backgroundColor: '#fff',
    margin: 16,
    paddingHorizontal: 16,
    borderRadius: 10,
  },
  item: {
    flexDirection: 'row',
    height: ITEM_HEIGHT,
    padding: 12,
    backgroundColor: '#fff',
    marginBottom: 8,
  },
  image: {
    width: 76,
    height: 76,
    borderRadius: 8,
  },
  content: {
    flex: 1,
    marginLeft: 12,
  },
  title: {
    fontSize: 16,
    fontWeight: '600',
  },
  price: {
    fontSize: 18,
    fontWeight: '700',
    color: '#007AFF',
  },
});
```

## Performance Checklist

- [ ] Enable Hermes engine
- [ ] Use FlatList with proper optimization props
- [ ] Implement debouncing for search input
- [ ] Memoize components with React.memo
- [ ] Use useCallback for event handlers
- [ ] Optimize images with Fast Image
- [ ] Implement request caching
- [ ] Use getItemLayout for FlatList
- [ ] Enable removeClippedSubviews
- [ ] Prevent memory leaks with proper cleanup
- [ ] Monitor performance with metrics
- [ ] Use RecyclerListView for very large lists
- [ ] Implement progressive image loading
- [ ] Batch API requests
- [ ] Use InteractionManager for non-critical tasks

## Next Steps

- [Mobile Components](./components.md)
- [Offline Capabilities](./offline.md)
- [Setup Guide](./setup.md)
