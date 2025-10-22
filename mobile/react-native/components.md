# React Native Search Components

Mobile-optimized search components for React Native applications with responsive design and native performance.

## SearchBar Component

### Basic SearchBar

```javascript
import React from 'react';
import { SearchBar } from '@searchkit/react-native';
import { StyleSheet } from 'react-native';

export default function BasicSearchBar() {
  return (
    <SearchBar
      placeholder="Search products..."
      showClearButton
      showVoiceSearch
      autoCapitalize="none"
      autoCorrect={false}
      returnKeyType="search"
      style={styles.searchBar}
    />
  );
}

const styles = StyleSheet.create({
  searchBar: {
    backgroundColor: '#f5f5f5',
    borderRadius: 10,
    paddingHorizontal: 15,
    height: 45,
  },
});
```

### Advanced SearchBar with Suggestions

```javascript
import React, { useState } from 'react';
import {
  View,
  TextInput,
  TouchableOpacity,
  FlatList,
  Text,
  StyleSheet,
  Keyboard,
  Platform,
} from 'react-native';
import Icon from 'react-native-vector-icons/Ionicons';
import { useSearchSuggestions } from '@searchkit/react-native';

export default function AdvancedSearchBar({ onSearch }) {
  const [query, setQuery] = useState('');
  const [isFocused, setIsFocused] = useState(false);
  const { suggestions, isLoading } = useSearchSuggestions(query);

  const handleSearch = (text) => {
    setQuery(text);
    onSearch(text);
    Keyboard.dismiss();
  };

  const handleSuggestionPress = (suggestion) => {
    setQuery(suggestion.query);
    handleSearch(suggestion.query);
    setIsFocused(false);
  };

  const clearSearch = () => {
    setQuery('');
    onSearch('');
  };

  return (
    <View style={styles.container}>
      <View style={[styles.searchBar, isFocused && styles.searchBarFocused]}>
        <Icon name="search" size={20} color="#666" style={styles.icon} />
        <TextInput
          style={styles.input}
          value={query}
          onChangeText={setQuery}
          onSubmitEditing={() => handleSearch(query)}
          onFocus={() => setIsFocused(true)}
          onBlur={() => setTimeout(() => setIsFocused(false), 200)}
          placeholder="Search products..."
          placeholderTextColor="#999"
          autoCapitalize="none"
          autoCorrect={false}
          returnKeyType="search"
        />
        {query.length > 0 && (
          <TouchableOpacity onPress={clearSearch} style={styles.clearButton}>
            <Icon name="close-circle" size={20} color="#999" />
          </TouchableOpacity>
        )}
      </View>

      {isFocused && suggestions.length > 0 && (
        <View style={styles.suggestionsContainer}>
          <FlatList
            data={suggestions}
            keyExtractor={(item) => item.query}
            renderItem={({ item }) => (
              <TouchableOpacity
                style={styles.suggestionItem}
                onPress={() => handleSuggestionPress(item)}
              >
                <Icon name="time-outline" size={18} color="#666" />
                <Text style={styles.suggestionText}>{item.query}</Text>
                <Text style={styles.suggestionCount}>
                  {item.nbHits} results
                </Text>
              </TouchableOpacity>
            )}
            style={styles.suggestionsList}
          />
        </View>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    zIndex: 10,
  },
  searchBar: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#f5f5f5',
    borderRadius: 10,
    paddingHorizontal: 12,
    height: 45,
    borderWidth: 1,
    borderColor: 'transparent',
  },
  searchBarFocused: {
    borderColor: '#007AFF',
    backgroundColor: '#fff',
    ...Platform.select({
      ios: {
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 4,
      },
      android: {
        elevation: 3,
      },
    }),
  },
  icon: {
    marginRight: 8,
  },
  input: {
    flex: 1,
    fontSize: 16,
    color: '#333',
    paddingVertical: 0,
  },
  clearButton: {
    padding: 4,
  },
  suggestionsContainer: {
    position: 'absolute',
    top: 50,
    left: 0,
    right: 0,
    backgroundColor: '#fff',
    borderRadius: 10,
    maxHeight: 300,
    ...Platform.select({
      ios: {
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 4 },
        shadowOpacity: 0.15,
        shadowRadius: 8,
      },
      android: {
        elevation: 8,
      },
    }),
  },
  suggestionsList: {
    padding: 8,
  },
  suggestionItem: {
    flexDirection: 'row',
    alignItems: 'center',
    paddingVertical: 12,
    paddingHorizontal: 12,
    borderRadius: 8,
  },
  suggestionText: {
    flex: 1,
    fontSize: 15,
    color: '#333',
    marginLeft: 10,
  },
  suggestionCount: {
    fontSize: 13,
    color: '#999',
  },
});
```

## SearchResults Component

### Grid Layout

```javascript
import React from 'react';
import {
  View,
  FlatList,
  Image,
  Text,
  TouchableOpacity,
  StyleSheet,
  Dimensions,
} from 'react-native';
import { useSearchResults } from '@searchkit/react-native';

const { width } = Dimensions.get('window');
const ITEM_WIDTH = (width - 48) / 2;

export default function SearchResultsGrid({ onItemPress }) {
  const {
    results,
    isLoading,
    hasMore,
    loadMore,
    refresh,
    isRefreshing,
  } = useSearchResults();

  const renderItem = ({ item }) => (
    <TouchableOpacity
      style={styles.gridItem}
      onPress={() => onItemPress(item)}
      activeOpacity={0.7}
    >
      <Image
        source={{ uri: item.image }}
        style={styles.gridImage}
        resizeMode="cover"
      />
      <View style={styles.gridContent}>
        <Text style={styles.gridTitle} numberOfLines={2}>
          {item.title}
        </Text>
        <Text style={styles.gridPrice}>${item.price.toFixed(2)}</Text>
        {item.rating && (
          <View style={styles.ratingContainer}>
            <Text style={styles.rating}>★ {item.rating.toFixed(1)}</Text>
            <Text style={styles.reviews}>({item.reviewCount})</Text>
          </View>
        )}
      </View>
    </TouchableOpacity>
  );

  return (
    <FlatList
      data={results}
      renderItem={renderItem}
      keyExtractor={(item) => item.objectID}
      numColumns={2}
      columnWrapperStyle={styles.row}
      contentContainerStyle={styles.container}
      onEndReached={loadMore}
      onEndReachedThreshold={0.5}
      refreshing={isRefreshing}
      onRefresh={refresh}
      ListEmptyComponent={
        !isLoading && (
          <View style={styles.emptyContainer}>
            <Text style={styles.emptyText}>No results found</Text>
          </View>
        )
      }
    />
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 16,
  },
  row: {
    justifyContent: 'space-between',
    marginBottom: 16,
  },
  gridItem: {
    width: ITEM_WIDTH,
    backgroundColor: '#fff',
    borderRadius: 12,
    overflow: 'hidden',
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  gridImage: {
    width: ITEM_WIDTH,
    height: ITEM_WIDTH,
    backgroundColor: '#f5f5f5',
  },
  gridContent: {
    padding: 12,
  },
  gridTitle: {
    fontSize: 14,
    fontWeight: '600',
    color: '#333',
    marginBottom: 4,
  },
  gridPrice: {
    fontSize: 16,
    fontWeight: '700',
    color: '#007AFF',
    marginBottom: 4,
  },
  ratingContainer: {
    flexDirection: 'row',
    alignItems: 'center',
  },
  rating: {
    fontSize: 12,
    color: '#FFB800',
    fontWeight: '600',
  },
  reviews: {
    fontSize: 11,
    color: '#999',
    marginLeft: 4,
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

### List Layout

```javascript
import React from 'react';
import {
  View,
  FlatList,
  Image,
  Text,
  TouchableOpacity,
  StyleSheet,
} from 'react-native';

export default function SearchResultsList({ results, onItemPress }) {
  const renderItem = ({ item }) => (
    <TouchableOpacity
      style={styles.listItem}
      onPress={() => onItemPress(item)}
      activeOpacity={0.7}
    >
      <Image
        source={{ uri: item.image }}
        style={styles.listImage}
        resizeMode="cover"
      />
      <View style={styles.listContent}>
        <Text style={styles.listTitle} numberOfLines={2}>
          {item.title}
        </Text>
        <Text style={styles.listDescription} numberOfLines={2}>
          {item.description}
        </Text>
        <View style={styles.listFooter}>
          <Text style={styles.listPrice}>${item.price.toFixed(2)}</Text>
          {item.inStock ? (
            <View style={styles.stockBadge}>
              <Text style={styles.stockText}>In Stock</Text>
            </View>
          ) : (
            <View style={[styles.stockBadge, styles.outOfStock]}>
              <Text style={[styles.stockText, styles.outOfStockText]}>
                Out of Stock
              </Text>
            </View>
          )}
        </View>
      </View>
    </TouchableOpacity>
  );

  return (
    <FlatList
      data={results}
      renderItem={renderItem}
      keyExtractor={(item) => item.objectID}
      contentContainerStyle={styles.container}
      ItemSeparatorComponent={() => <View style={styles.separator} />}
    />
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 16,
  },
  listItem: {
    flexDirection: 'row',
    backgroundColor: '#fff',
    borderRadius: 12,
    overflow: 'hidden',
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  listImage: {
    width: 100,
    height: 100,
    backgroundColor: '#f5f5f5',
  },
  listContent: {
    flex: 1,
    padding: 12,
    justifyContent: 'space-between',
  },
  listTitle: {
    fontSize: 16,
    fontWeight: '600',
    color: '#333',
    marginBottom: 4,
  },
  listDescription: {
    fontSize: 14,
    color: '#666',
    marginBottom: 8,
  },
  listFooter: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'space-between',
  },
  listPrice: {
    fontSize: 18,
    fontWeight: '700',
    color: '#007AFF',
  },
  stockBadge: {
    paddingHorizontal: 8,
    paddingVertical: 4,
    backgroundColor: '#34C759',
    borderRadius: 4,
  },
  stockText: {
    fontSize: 11,
    fontWeight: '600',
    color: '#fff',
  },
  outOfStock: {
    backgroundColor: '#FF3B30',
  },
  outOfStockText: {
    color: '#fff',
  },
  separator: {
    height: 12,
  },
});
```

## Filters Component

```javascript
import React, { useState } from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  ScrollView,
  StyleSheet,
  Modal,
} from 'react-native';
import { useFilters } from '@searchkit/react-native';
import Icon from 'react-native-vector-icons/Ionicons';

export default function SearchFilters() {
  const [modalVisible, setModalVisible] = useState(false);
  const { facets, toggleFacet, clearFilters, activeFilters } = useFilters();

  const renderFacetGroup = (facetName, facetData) => (
    <View key={facetName} style={styles.facetGroup}>
      <Text style={styles.facetTitle}>{facetName}</Text>
      {facetData.map((item) => (
        <TouchableOpacity
          key={item.value}
          style={styles.facetItem}
          onPress={() => toggleFacet(facetName, item.value)}
        >
          <View
            style={[
              styles.checkbox,
              item.isRefined && styles.checkboxActive,
            ]}
          >
            {item.isRefined && (
              <Icon name="checkmark" size={16} color="#fff" />
            )}
          </View>
          <Text style={styles.facetLabel}>{item.label}</Text>
          <Text style={styles.facetCount}>({item.count})</Text>
        </TouchableOpacity>
      ))}
    </View>
  );

  return (
    <View>
      <TouchableOpacity
        style={styles.filterButton}
        onPress={() => setModalVisible(true)}
      >
        <Icon name="options-outline" size={20} color="#007AFF" />
        <Text style={styles.filterButtonText}>Filters</Text>
        {activeFilters.length > 0 && (
          <View style={styles.badge}>
            <Text style={styles.badgeText}>{activeFilters.length}</Text>
          </View>
        )}
      </TouchableOpacity>

      <Modal
        visible={modalVisible}
        animationType="slide"
        presentationStyle="pageSheet"
        onRequestClose={() => setModalVisible(false)}
      >
        <View style={styles.modalContainer}>
          <View style={styles.modalHeader}>
            <TouchableOpacity
              onPress={() => setModalVisible(false)}
              style={styles.closeButton}
            >
              <Icon name="close" size={24} color="#333" />
            </TouchableOpacity>
            <Text style={styles.modalTitle}>Filters</Text>
            <TouchableOpacity onPress={clearFilters}>
              <Text style={styles.clearText}>Clear All</Text>
            </TouchableOpacity>
          </View>

          <ScrollView style={styles.modalContent}>
            {Object.entries(facets).map(([name, data]) =>
              renderFacetGroup(name, data)
            )}
          </ScrollView>

          <View style={styles.modalFooter}>
            <TouchableOpacity
              style={styles.applyButton}
              onPress={() => setModalVisible(false)}
            >
              <Text style={styles.applyButtonText}>
                Apply Filters ({activeFilters.length})
              </Text>
            </TouchableOpacity>
          </View>
        </View>
      </Modal>
    </View>
  );
}

const styles = StyleSheet.create({
  filterButton: {
    flexDirection: 'row',
    alignItems: 'center',
    paddingHorizontal: 16,
    paddingVertical: 8,
    backgroundColor: '#fff',
    borderRadius: 20,
    borderWidth: 1,
    borderColor: '#007AFF',
  },
  filterButtonText: {
    fontSize: 14,
    color: '#007AFF',
    fontWeight: '600',
    marginLeft: 6,
  },
  badge: {
    backgroundColor: '#007AFF',
    borderRadius: 10,
    width: 20,
    height: 20,
    justifyContent: 'center',
    alignItems: 'center',
    marginLeft: 6,
  },
  badgeText: {
    color: '#fff',
    fontSize: 11,
    fontWeight: '700',
  },
  modalContainer: {
    flex: 1,
    backgroundColor: '#fff',
  },
  modalHeader: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'space-between',
    paddingHorizontal: 16,
    paddingVertical: 16,
    borderBottomWidth: 1,
    borderBottomColor: '#e0e0e0',
  },
  closeButton: {
    width: 40,
  },
  modalTitle: {
    fontSize: 18,
    fontWeight: '700',
    color: '#333',
  },
  clearText: {
    fontSize: 14,
    color: '#007AFF',
    fontWeight: '600',
  },
  modalContent: {
    flex: 1,
    padding: 16,
  },
  facetGroup: {
    marginBottom: 24,
  },
  facetTitle: {
    fontSize: 16,
    fontWeight: '700',
    color: '#333',
    marginBottom: 12,
    textTransform: 'uppercase',
    letterSpacing: 0.5,
  },
  facetItem: {
    flexDirection: 'row',
    alignItems: 'center',
    paddingVertical: 12,
  },
  checkbox: {
    width: 24,
    height: 24,
    borderRadius: 6,
    borderWidth: 2,
    borderColor: '#ddd',
    justifyContent: 'center',
    alignItems: 'center',
    marginRight: 12,
  },
  checkboxActive: {
    backgroundColor: '#007AFF',
    borderColor: '#007AFF',
  },
  facetLabel: {
    flex: 1,
    fontSize: 15,
    color: '#333',
  },
  facetCount: {
    fontSize: 13,
    color: '#999',
  },
  modalFooter: {
    padding: 16,
    borderTopWidth: 1,
    borderTopColor: '#e0e0e0',
  },
  applyButton: {
    backgroundColor: '#007AFF',
    borderRadius: 10,
    paddingVertical: 16,
    alignItems: 'center',
  },
  applyButtonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: '700',
  },
});
```

## Complete Search Screen Example

```javascript
import React, { useState } from 'react';
import {
  View,
  SafeAreaView,
  StyleSheet,
  StatusBar,
  Platform,
} from 'react-native';
import AdvancedSearchBar from './AdvancedSearchBar';
import SearchResultsGrid from './SearchResultsGrid';
import SearchFilters from './SearchFilters';
import { SearchProvider } from '@searchkit/react-native';
import { searchClient } from '../config/search';

export default function SearchScreen({ navigation }) {
  const [query, setQuery] = useState('');

  const handleItemPress = (item) => {
    navigation.navigate('ProductDetail', { productId: item.objectID });
  };

  return (
    <SearchProvider client={searchClient} query={query}>
      <SafeAreaView style={styles.container}>
        <StatusBar
          barStyle={Platform.OS === 'ios' ? 'dark-content' : 'light-content'}
        />
        <View style={styles.header}>
          <AdvancedSearchBar onSearch={setQuery} />
          <View style={styles.filterContainer}>
            <SearchFilters />
          </View>
        </View>
        <SearchResultsGrid onItemPress={handleItemPress} />
      </SafeAreaView>
    </SearchProvider>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f8f8f8',
  },
  header: {
    backgroundColor: '#fff',
    paddingHorizontal: 16,
    paddingTop: 16,
    paddingBottom: 12,
    borderBottomWidth: 1,
    borderBottomColor: '#e0e0e0',
  },
  filterContainer: {
    marginTop: 12,
  },
});
```

## Next Steps

- [Offline Search Capabilities](./offline.md)
- [Performance Optimization](./performance.md)
- [Setup Guide](./setup.md)
