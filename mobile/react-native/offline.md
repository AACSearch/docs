# Offline Search Capabilities

Implement robust offline search functionality in React Native applications with local caching and synchronization.

## Overview

Offline search enables users to search through cached content when network connectivity is unavailable, providing a seamless user experience.

## Installation

Install required dependencies:

```bash
npm install @react-native-async-storage/async-storage
npm install @searchkit/react-native-offline
npm install react-native-netinfo
```

### Platform-Specific Setup

#### iOS

```bash
cd ios
pod install
```

#### Android

No additional setup required for Android.

## Configuration

### Initialize Offline Storage

```javascript
// src/config/offline.js
import AsyncStorage from '@react-native-async-storage/async-storage';
import { OfflineSearchClient } from '@searchkit/react-native-offline';
import NetInfo from '@react-native-community/netinfo';

export const offlineConfig = {
  storage: AsyncStorage,
  maxCacheSize: 50 * 1024 * 1024, // 50MB
  maxCacheAge: 7 * 24 * 60 * 60 * 1000, // 7 days
  syncStrategy: 'background',
  compressionEnabled: true,
  encryptionEnabled: false,
};

export const offlineClient = new OfflineSearchClient({
  ...offlineConfig,
  onSyncComplete: (stats) => {
    console.log('Sync complete:', stats);
  },
  onSyncError: (error) => {
    console.error('Sync error:', error);
  },
});

// Monitor network connectivity
NetInfo.addEventListener((state) => {
  if (state.isConnected) {
    offlineClient.sync();
  }
});
```

## Offline Search Implementation

### Basic Offline Search Hook

```javascript
// src/hooks/useOfflineSearch.js
import { useState, useEffect } from 'react';
import { offlineClient } from '../config/offline';
import NetInfo from '@react-native-community/netinfo';

export function useOfflineSearch(query, options = {}) {
  const [results, setResults] = useState([]);
  const [isLoading, setIsLoading] = useState(false);
  const [isOffline, setIsOffline] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener((state) => {
      setIsOffline(!state.isConnected);
    });

    return () => unsubscribe();
  }, []);

  useEffect(() => {
    if (!query) {
      setResults([]);
      return;
    }

    const search = async () => {
      setIsLoading(true);
      setError(null);

      try {
        const searchResults = await offlineClient.search(query, {
          ...options,
          fallbackToCache: true,
        });

        setResults(searchResults.hits);
      } catch (err) {
        setError(err);
        console.error('Search error:', err);
      } finally {
        setIsLoading(false);
      }
    };

    search();
  }, [query, options]);

  return {
    results,
    isLoading,
    isOffline,
    error,
  };
}
```

### Offline Search Component

```javascript
import React, { useState } from 'react';
import {
  View,
  TextInput,
  FlatList,
  Text,
  StyleSheet,
  ActivityIndicator,
} from 'react-native';
import { useOfflineSearch } from '../hooks/useOfflineSearch';
import Icon from 'react-native-vector-icons/Ionicons';

export default function OfflineSearchComponent() {
  const [query, setQuery] = useState('');
  const { results, isLoading, isOffline, error } = useOfflineSearch(query);

  return (
    <View style={styles.container}>
      {isOffline && (
        <View style={styles.offlineBanner}>
          <Icon name="cloud-offline" size={16} color="#fff" />
          <Text style={styles.offlineText}>
            Offline Mode - Searching cached content
          </Text>
        </View>
      )}

      <View style={styles.searchContainer}>
        <TextInput
          style={styles.input}
          value={query}
          onChangeText={setQuery}
          placeholder="Search offline..."
          placeholderTextColor="#999"
        />
        {isLoading && (
          <ActivityIndicator style={styles.loader} color="#007AFF" />
        )}
      </View>

      {error && (
        <View style={styles.errorContainer}>
          <Text style={styles.errorText}>Error: {error.message}</Text>
        </View>
      )}

      <FlatList
        data={results}
        keyExtractor={(item) => item.objectID}
        renderItem={({ item }) => (
          <View style={styles.resultItem}>
            <Text style={styles.resultTitle}>{item.title}</Text>
            <Text style={styles.resultDescription}>{item.description}</Text>
          </View>
        )}
        ListEmptyComponent={
          !isLoading && query && (
            <View style={styles.emptyContainer}>
              <Text style={styles.emptyText}>No results found</Text>
            </View>
          )
        }
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f8f8f8',
  },
  offlineBanner: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'center',
    backgroundColor: '#FF9500',
    paddingVertical: 8,
    gap: 8,
  },
  offlineText: {
    color: '#fff',
    fontSize: 14,
    fontWeight: '600',
  },
  searchContainer: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#fff',
    margin: 16,
    borderRadius: 10,
    paddingHorizontal: 16,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  input: {
    flex: 1,
    height: 45,
    fontSize: 16,
  },
  loader: {
    marginLeft: 8,
  },
  errorContainer: {
    backgroundColor: '#FF3B30',
    margin: 16,
    padding: 12,
    borderRadius: 8,
  },
  errorText: {
    color: '#fff',
    fontSize: 14,
  },
  resultItem: {
    backgroundColor: '#fff',
    marginHorizontal: 16,
    marginBottom: 12,
    padding: 16,
    borderRadius: 10,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.1,
    shadowRadius: 2,
    elevation: 2,
  },
  resultTitle: {
    fontSize: 16,
    fontWeight: '600',
    color: '#333',
    marginBottom: 4,
  },
  resultDescription: {
    fontSize: 14,
    color: '#666',
  },
  emptyContainer: {
    padding: 40,
    alignItems: 'center',
  },
  emptyText: {
    fontSize: 16,
    color: '#999',
  },
});
```

## Cache Management

### Cache Service

```javascript
// src/services/CacheService.js
import AsyncStorage from '@react-native-async-storage/async-storage';
import { offlineClient } from '../config/offline';

class CacheService {
  static CACHE_PREFIX = '@search_cache:';

  // Pre-cache popular searches
  async precachePopularSearches(queries) {
    for (const query of queries) {
      try {
        await offlineClient.search(query, { cache: true });
        console.log(`Cached: ${query}`);
      } catch (error) {
        console.error(`Failed to cache ${query}:`, error);
      }
    }
  }

  // Cache specific categories
  async precacheCategory(category, options = {}) {
    try {
      const results = await offlineClient.search('', {
        filters: `category:${category}`,
        hitsPerPage: 100,
        cache: true,
        ...options,
      });
      return results.nbHits;
    } catch (error) {
      console.error(`Failed to cache category ${category}:`, error);
      return 0;
    }
  }

  // Get cache statistics
  async getCacheStats() {
    try {
      const keys = await AsyncStorage.getAllKeys();
      const cacheKeys = keys.filter((key) =>
        key.startsWith(this.CACHE_PREFIX)
      );

      let totalSize = 0;
      const items = [];

      for (const key of cacheKeys) {
        const value = await AsyncStorage.getItem(key);
        const size = new Blob([value]).size;
        totalSize += size;

        items.push({
          key: key.replace(this.CACHE_PREFIX, ''),
          size,
          timestamp: JSON.parse(value).timestamp,
        });
      }

      return {
        itemCount: items.length,
        totalSize,
        items: items.sort((a, b) => b.timestamp - a.timestamp),
      };
    } catch (error) {
      console.error('Failed to get cache stats:', error);
      return null;
    }
  }

  // Clear old cache entries
  async clearOldCache(maxAge = 7 * 24 * 60 * 60 * 1000) {
    try {
      const keys = await AsyncStorage.getAllKeys();
      const cacheKeys = keys.filter((key) =>
        key.startsWith(this.CACHE_PREFIX)
      );

      const now = Date.now();
      let removedCount = 0;

      for (const key of cacheKeys) {
        const value = await AsyncStorage.getItem(key);
        const data = JSON.parse(value);

        if (now - data.timestamp > maxAge) {
          await AsyncStorage.removeItem(key);
          removedCount++;
        }
      }

      return removedCount;
    } catch (error) {
      console.error('Failed to clear old cache:', error);
      return 0;
    }
  }

  // Clear all cache
  async clearAllCache() {
    try {
      const keys = await AsyncStorage.getAllKeys();
      const cacheKeys = keys.filter((key) =>
        key.startsWith(this.CACHE_PREFIX)
      );
      await AsyncStorage.multiRemove(cacheKeys);
      return cacheKeys.length;
    } catch (error) {
      console.error('Failed to clear all cache:', error);
      return 0;
    }
  }
}

export default new CacheService();
```

### Cache Management UI

```javascript
import React, { useState, useEffect } from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
  Alert,
  ScrollView,
} from 'react-native';
import CacheService from '../services/CacheService';

export default function CacheManagementScreen() {
  const [stats, setStats] = useState(null);
  const [isLoading, setIsLoading] = useState(false);

  useEffect(() => {
    loadStats();
  }, []);

  const loadStats = async () => {
    const cacheStats = await CacheService.getCacheStats();
    setStats(cacheStats);
  };

  const formatBytes = (bytes) => {
    if (bytes === 0) return '0 Bytes';
    const k = 1024;
    const sizes = ['Bytes', 'KB', 'MB', 'GB'];
    const i = Math.floor(Math.log(bytes) / Math.log(k));
    return Math.round(bytes / Math.pow(k, i) * 100) / 100 + ' ' + sizes[i];
  };

  const handleClearOldCache = async () => {
    setIsLoading(true);
    const removed = await CacheService.clearOldCache();
    setIsLoading(false);
    Alert.alert('Success', `Removed ${removed} old cache entries`);
    loadStats();
  };

  const handleClearAllCache = async () => {
    Alert.alert(
      'Clear All Cache',
      'Are you sure you want to clear all cached search data?',
      [
        { text: 'Cancel', style: 'cancel' },
        {
          text: 'Clear',
          style: 'destructive',
          onPress: async () => {
            setIsLoading(true);
            const removed = await CacheService.clearAllCache();
            setIsLoading(false);
            Alert.alert('Success', `Removed ${removed} cache entries`);
            loadStats();
          },
        },
      ]
    );
  };

  const handlePrecache = async () => {
    setIsLoading(true);
    const popularSearches = ['electronics', 'clothing', 'books', 'home'];
    await CacheService.precachePopularSearches(popularSearches);
    setIsLoading(false);
    Alert.alert('Success', 'Popular searches cached');
    loadStats();
  };

  return (
    <ScrollView style={styles.container}>
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Cache Statistics</Text>
        {stats && (
          <View style={styles.statsContainer}>
            <View style={styles.statRow}>
              <Text style={styles.statLabel}>Cached Items:</Text>
              <Text style={styles.statValue}>{stats.itemCount}</Text>
            </View>
            <View style={styles.statRow}>
              <Text style={styles.statLabel}>Total Size:</Text>
              <Text style={styles.statValue}>
                {formatBytes(stats.totalSize)}
              </Text>
            </View>
          </View>
        )}
      </View>

      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Cache Actions</Text>
        <TouchableOpacity
          style={styles.button}
          onPress={handlePrecache}
          disabled={isLoading}
        >
          <Text style={styles.buttonText}>Precache Popular Searches</Text>
        </TouchableOpacity>

        <TouchableOpacity
          style={[styles.button, styles.warningButton]}
          onPress={handleClearOldCache}
          disabled={isLoading}
        >
          <Text style={styles.buttonText}>Clear Old Cache (7+ days)</Text>
        </TouchableOpacity>

        <TouchableOpacity
          style={[styles.button, styles.dangerButton]}
          onPress={handleClearAllCache}
          disabled={isLoading}
        >
          <Text style={styles.buttonText}>Clear All Cache</Text>
        </TouchableOpacity>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f8f8f8',
  },
  section: {
    backgroundColor: '#fff',
    margin: 16,
    padding: 16,
    borderRadius: 10,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  sectionTitle: {
    fontSize: 18,
    fontWeight: '700',
    color: '#333',
    marginBottom: 16,
  },
  statsContainer: {
    gap: 12,
  },
  statRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  statLabel: {
    fontSize: 16,
    color: '#666',
  },
  statValue: {
    fontSize: 16,
    fontWeight: '600',
    color: '#333',
  },
  button: {
    backgroundColor: '#007AFF',
    borderRadius: 10,
    paddingVertical: 14,
    alignItems: 'center',
    marginBottom: 12,
  },
  warningButton: {
    backgroundColor: '#FF9500',
  },
  dangerButton: {
    backgroundColor: '#FF3B30',
  },
  buttonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: '600',
  },
});
```

## Background Sync

```javascript
// src/services/BackgroundSyncService.js
import BackgroundFetch from 'react-native-background-fetch';
import { offlineClient } from '../config/offline';
import NetInfo from '@react-native-community/netinfo';

class BackgroundSyncService {
  async configure() {
    try {
      await BackgroundFetch.configure(
        {
          minimumFetchInterval: 15, // minutes
          stopOnTerminate: false,
          enableHeadless: true,
          startOnBoot: true,
          requiredNetworkType: BackgroundFetch.NETWORK_TYPE_ANY,
        },
        async (taskId) => {
          console.log('[BackgroundFetch] Task started:', taskId);
          await this.performSync();
          BackgroundFetch.finish(taskId);
        },
        (taskId) => {
          console.log('[BackgroundFetch] Task timeout:', taskId);
          BackgroundFetch.finish(taskId);
        }
      );

      console.log('[BackgroundFetch] Configured successfully');
    } catch (error) {
      console.error('[BackgroundFetch] Configuration error:', error);
    }
  }

  async performSync() {
    const networkState = await NetInfo.fetch();

    if (!networkState.isConnected) {
      console.log('[BackgroundSync] No network connection');
      return;
    }

    try {
      await offlineClient.sync();
      console.log('[BackgroundSync] Sync completed');
    } catch (error) {
      console.error('[BackgroundSync] Sync error:', error);
    }
  }

  async scheduleSync() {
    await BackgroundFetch.scheduleTask({
      taskId: 'com.searchapp.sync',
      delay: 0,
      periodic: true,
      forceAlarmManager: true,
    });
  }
}

export default new BackgroundSyncService();
```

## Complete App Example with Offline Support

```javascript
// App.js
import React, { useEffect } from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import { SearchProvider } from '@searchkit/react-native';
import { offlineClient } from './src/config/offline';
import BackgroundSyncService from './src/services/BackgroundSyncService';
import SearchScreen from './src/screens/SearchScreen';
import CacheManagementScreen from './src/screens/CacheManagementScreen';

const Stack = createStackNavigator();

export default function App() {
  useEffect(() => {
    // Initialize background sync
    BackgroundSyncService.configure();
    BackgroundSyncService.scheduleSync();

    // Initialize offline client
    offlineClient.initialize();
  }, []);

  return (
    <SearchProvider client={offlineClient} enableOffline>
      <NavigationContainer>
        <Stack.Navigator>
          <Stack.Screen
            name="Search"
            component={SearchScreen}
            options={{ title: 'Search' }}
          />
          <Stack.Screen
            name="CacheManagement"
            component={CacheManagementScreen}
            options={{ title: 'Cache Management' }}
          />
        </Stack.Navigator>
      </NavigationContainer>
    </SearchProvider>
  );
}
```

## Testing Offline Mode

```javascript
// __tests__/OfflineSearch.test.js
import { renderHook, waitFor } from '@testing-library/react-native';
import { useOfflineSearch } from '../src/hooks/useOfflineSearch';
import NetInfo from '@react-native-community/netinfo';

jest.mock('@react-native-community/netinfo');

describe('Offline Search', () => {
  it('should search from cache when offline', async () => {
    NetInfo.fetch.mockResolvedValue({ isConnected: false });

    const { result } = renderHook(() => useOfflineSearch('test query'));

    await waitFor(() => {
      expect(result.current.isOffline).toBe(true);
      expect(result.current.results).toBeDefined();
    });
  });

  it('should sync when coming back online', async () => {
    const listeners = [];
    NetInfo.addEventListener.mockImplementation((listener) => {
      listeners.push(listener);
    });

    renderHook(() => useOfflineSearch('test'));

    // Simulate going online
    listeners.forEach((listener) =>
      listener({ isConnected: true })
    );

    await waitFor(() => {
      // Verify sync was triggered
    });
  });
});
```

## Next Steps

- [Performance Optimization](./performance.md)
- [Mobile Components](./components.md)
- [Setup Guide](./setup.md)
