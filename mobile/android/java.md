# Java Support

Complete guide to implementing search functionality in Android applications using Java with XML layouts and modern architecture components.

## Java SearchClient

### SearchClient Implementation

```java
package com.example.searchapp.data;

import android.util.Log;
import com.example.searchapp.BuildConfig;
import com.example.searchapp.config.SearchConfig;
import okhttp3.OkHttpClient;
import okhttp3.logging.HttpLoggingInterceptor;
import retrofit2.Call;
import retrofit2.Callback;
import retrofit2.Response;
import retrofit2.Retrofit;
import retrofit2.converter.gson.GsonConverterFactory;

import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.TimeUnit;

public class SearchClient {
    private static final String TAG = "SearchClient";
    private static SearchClient instance;

    private final OkHttpClient okHttpClient;
    private final Retrofit retrofit;
    private final SearchService searchService;

    private SearchClient() {
        // Configure OkHttp
        HttpLoggingInterceptor loggingInterceptor = new HttpLoggingInterceptor();
        loggingInterceptor.setLevel(
            BuildConfig.DEBUG
                ? HttpLoggingInterceptor.Level.BODY
                : HttpLoggingInterceptor.Level.NONE
        );

        okHttpClient = new OkHttpClient.Builder()
            .connectTimeout(SearchConfig.TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .readTimeout(SearchConfig.TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .writeTimeout(SearchConfig.TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .addInterceptor(chain -> {
                okhttp3.Request request = chain.request().newBuilder()
                    .addHeader("X-API-Key", SearchConfig.getApiKey())
                    .addHeader("X-App-Id", SearchConfig.getAppId())
                    .build();
                return chain.proceed(request);
            })
            .addInterceptor(loggingInterceptor)
            .build();

        // Configure Retrofit
        retrofit = new Retrofit.Builder()
            .baseUrl(SearchConfig.BASE_URL)
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create())
            .build();

        searchService = retrofit.create(SearchService.class);
    }

    public static synchronized SearchClient getInstance() {
        if (instance == null) {
            instance = new SearchClient();
        }
        return instance;
    }

    public void search(
        String query,
        Map<String, Object> parameters,
        SearchCallback callback
    ) {
        Map<String, Object> params = new HashMap<>();
        if (parameters != null) {
            params.putAll(parameters);
        }

        params.putIfAbsent("hitsPerPage", SearchConfig.MAX_RESULTS);
        params.putIfAbsent("attributesToRetrieve", SearchConfig.getAttributesToRetrieve());
        params.putIfAbsent("attributesToHighlight", SearchConfig.getAttributesToHighlight());

        Call<SearchResponse> call = searchService.search(
            SearchConfig.getIndexName(),
            query,
            params
        );

        call.enqueue(new Callback<SearchResponse>() {
            @Override
            public void onResponse(Call<SearchResponse> call, Response<SearchResponse> response) {
                if (response.isSuccessful() && response.body() != null) {
                    callback.onSuccess(response.body());
                } else {
                    callback.onError(new Exception("Search failed: " + response.message()));
                }
            }

            @Override
            public void onFailure(Call<SearchResponse> call, Throwable t) {
                Log.e(TAG, "Search error", t);
                callback.onError(new Exception(t));
            }
        });
    }

    public void getSuggestions(String query, SuggestionsCallback callback) {
        Call<SuggestionsResponse> call = searchService.getSuggestions(
            SearchConfig.getIndexName(),
            query
        );

        call.enqueue(new Callback<SuggestionsResponse>() {
            @Override
            public void onResponse(
                Call<SuggestionsResponse> call,
                Response<SuggestionsResponse> response
            ) {
                if (response.isSuccessful() && response.body() != null) {
                    callback.onSuccess(response.body().getSuggestions());
                } else {
                    callback.onError(new Exception("Suggestions failed: " + response.message()));
                }
            }

            @Override
            public void onFailure(Call<SuggestionsResponse> call, Throwable t) {
                Log.e(TAG, "Suggestions error", t);
                callback.onError(new Exception(t));
            }
        });
    }

    public interface SearchCallback {
        void onSuccess(SearchResponse response);
        void onError(Exception error);
    }

    public interface SuggestionsCallback {
        void onSuccess(java.util.List<String> suggestions);
        void onError(Exception error);
    }
}
```

## ViewModel with LiveData

### SearchViewModel

```java
package com.example.searchapp.ui.viewmodel;

import androidx.lifecycle.LiveData;
import androidx.lifecycle.MutableLiveData;
import androidx.lifecycle.ViewModel;
import com.example.searchapp.data.SearchClient;
import com.example.searchapp.data.SearchResponse;
import com.example.searchapp.data.SearchResult;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class SearchViewModel extends ViewModel {
    private final SearchClient searchClient;

    private final MutableLiveData<String> query = new MutableLiveData<>("");
    private final MutableLiveData<List<SearchResult>> results = new MutableLiveData<>(new ArrayList<>());
    private final MutableLiveData<List<String>> suggestions = new MutableLiveData<>(new ArrayList<>());
    private final MutableLiveData<Boolean> isLoading = new MutableLiveData<>(false);
    private final MutableLiveData<String> error = new MutableLiveData<>(null);
    private final MutableLiveData<Boolean> hasMore = new MutableLiveData<>(false);

    private int currentPage = 0;

    public SearchViewModel() {
        this(SearchClient.getInstance());
    }

    public SearchViewModel(SearchClient searchClient) {
        this.searchClient = searchClient;
    }

    public LiveData<String> getQuery() {
        return query;
    }

    public LiveData<List<SearchResult>> getResults() {
        return results;
    }

    public LiveData<List<String>> getSuggestions() {
        return suggestions;
    }

    public LiveData<Boolean> getIsLoading() {
        return isLoading;
    }

    public LiveData<String> getError() {
        return error;
    }

    public LiveData<Boolean> getHasMore() {
        return hasMore;
    }

    public void updateQuery(String newQuery) {
        query.setValue(newQuery);
        if (newQuery != null && !newQuery.isEmpty()) {
            loadSuggestions(newQuery);
        } else {
            suggestions.setValue(new ArrayList<>());
        }
    }

    public void search() {
        String searchQuery = query.getValue();
        if (searchQuery == null || searchQuery.isEmpty()) {
            clear();
            return;
        }

        isLoading.setValue(true);
        error.setValue(null);
        currentPage = 0;

        searchClient.search(searchQuery, null, new SearchClient.SearchCallback() {
            @Override
            public void onSuccess(SearchResponse response) {
                results.setValue(response.getHits());
                hasMore.setValue(response.getHits().size() < response.getNbHits());
                isLoading.setValue(false);
                suggestions.setValue(new ArrayList<>());
            }

            @Override
            public void onError(Exception e) {
                error.setValue(e.getMessage());
                isLoading.setValue(false);
            }
        });
    }

    public void loadMore() {
        Boolean loading = isLoading.getValue();
        Boolean more = hasMore.getValue();

        if (loading != null && loading) return;
        if (more != null && !more) return;

        isLoading.setValue(true);
        currentPage++;

        Map<String, Object> params = new HashMap<>();
        params.put("page", currentPage);

        searchClient.search(query.getValue(), params, new SearchClient.SearchCallback() {
            @Override
            public void onSuccess(SearchResponse response) {
                List<SearchResult> currentResults = results.getValue();
                if (currentResults == null) {
                    currentResults = new ArrayList<>();
                }

                List<SearchResult> newResults = new ArrayList<>(currentResults);
                newResults.addAll(response.getHits());

                results.setValue(newResults);
                hasMore.setValue(newResults.size() < response.getNbHits());
                isLoading.setValue(false);
            }

            @Override
            public void onError(Exception e) {
                error.setValue(e.getMessage());
                isLoading.setValue(false);
            }
        });
    }

    private void loadSuggestions(String searchQuery) {
        searchClient.getSuggestions(searchQuery, new SearchClient.SuggestionsCallback() {
            @Override
            public void onSuccess(List<String> newSuggestions) {
                suggestions.setValue(newSuggestions);
            }

            @Override
            public void onError(Exception e) {
                // Silently fail for suggestions
            }
        });
    }

    public void clearError() {
        error.setValue(null);
    }

    public void clear() {
        query.setValue("");
        results.setValue(new ArrayList<>());
        suggestions.setValue(new ArrayList<>());
        error.setValue(null);
        hasMore.setValue(false);
        currentPage = 0;
    }
}
```

## XML Layouts

### Search Screen Layout

```xml
<!-- res/layout/activity_search.xml -->
<?xml version="1.0" encoding="utf-8"?>
<androidx.coordinatorlayout.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <com.google.android.material.appbar.AppBarLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <com.google.android.material.appbar.MaterialToolbar
            android:id="@+id/toolbar"
            android:layout_width="match_parent"
            android:layout_height="?attr/actionBarSize"
            app:title="Search" />

        <com.google.android.material.search.SearchBar
            android:id="@+id/searchBar"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_margin="16dp"
            android:hint="Search..."
            app:iconifiedByDefault="false" />

    </com.google.android.material.appbar.AppBarLayout>

    <FrameLayout
        android:id="@+id/contentFrame"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_behavior="@string/appbar_scrolling_view_behavior">

        <androidx.recyclerview.widget.RecyclerView
            android:id="@+id/recyclerView"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:clipToPadding="false"
            android:padding="16dp" />

        <ProgressBar
            android:id="@+id/progressBar"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:visibility="gone" />

        <LinearLayout
            android:id="@+id/emptyView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:gravity="center"
            android:orientation="vertical"
            android:visibility="gone">

            <ImageView
                android:layout_width="64dp"
                android:layout_height="64dp"
                android:src="@drawable/ic_search"
                android:contentDescription="@string/search_icon"
                app:tint="@color/gray_400" />

            <TextView
                android:id="@+id/emptyText"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginTop="16dp"
                android:text="@string/start_searching"
                android:textSize="16sp"
                android:textColor="@color/gray_600" />

        </LinearLayout>

        <com.google.android.material.card.MaterialCardView
            android:id="@+id/errorCard"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:layout_margin="32dp"
            android:visibility="gone"
            app:cardElevation="4dp">

            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:padding="24dp">

                <TextView
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="@string/error"
                    android:textSize="20sp"
                    android:textColor="@color/error"
                    android:textStyle="bold" />

                <TextView
                    android:id="@+id/errorText"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:layout_marginTop="8dp"
                    android:textSize="14sp" />

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginTop="16dp"
                    android:gravity="end"
                    android:orientation="horizontal">

                    <com.google.android.material.button.MaterialButton
                        android:id="@+id/dismissButton"
                        style="@style/Widget.Material3.Button.TextButton"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:text="@string/dismiss" />

                    <com.google.android.material.button.MaterialButton
                        android:id="@+id/retryButton"
                        style="@style/Widget.Material3.Button.TonalButton"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:layout_marginStart="8dp"
                        android:text="@string/retry" />

                </LinearLayout>

            </LinearLayout>

        </com.google.android.material.card.MaterialCardView>

    </FrameLayout>

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

### Search Result Item Layout

```xml
<!-- res/layout/item_search_result.xml -->
<?xml version="1.0" encoding="utf-8"?>
<com.google.android.material.card.MaterialCardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginBottom="12dp"
    app:cardElevation="2dp"
    app:cardCornerRadius="12dp">

    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="12dp">

        <ImageView
            android:id="@+id/productImage"
            android:layout_width="80dp"
            android:layout_height="80dp"
            android:scaleType="centerCrop"
            android:contentDescription="@string/product_image"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            tools:src="@tools:sample/backgrounds/scenic" />

        <TextView
            android:id="@+id/titleText"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_marginStart="12dp"
            android:maxLines="2"
            android:ellipsize="end"
            android:textSize="16sp"
            android:textStyle="bold"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toEndOf="@id/productImage"
            app:layout_constraintTop_toTopOf="parent"
            tools:text="Product Title" />

        <TextView
            android:id="@+id/descriptionText"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_marginTop="4dp"
            android:maxLines="2"
            android:ellipsize="end"
            android:textSize="14sp"
            android:textColor="@color/gray_600"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="@id/titleText"
            app:layout_constraintTop_toBottomOf="@id/titleText"
            tools:text="Product description goes here" />

        <TextView
            android:id="@+id/priceText"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:textSize="18sp"
            android:textStyle="bold"
            android:textColor="@color/primary"
            app:layout_constraintStart_toStartOf="@id/titleText"
            app:layout_constraintTop_toBottomOf="@id/descriptionText"
            app:layout_constraintBottom_toBottomOf="parent"
            tools:text="$99.99" />

        <com.google.android.material.chip.Chip
            android:id="@+id/stockChip"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/in_stock"
            android:textSize="11sp"
            app:chipBackgroundColor="@color/green"
            app:chipMinHeight="24dp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintTop_toTopOf="@id/priceText"
            app:layout_constraintBottom_toBottomOf="@id/priceText" />

    </androidx.constraintlayout.widget.ConstraintLayout>

</com.google.android.material.card.MaterialCardView>
```

## RecyclerView Adapter

```java
package com.example.searchapp.ui.adapter;

import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.ImageView;
import android.widget.TextView;
import androidx.annotation.NonNull;
import androidx.recyclerview.widget.RecyclerView;
import com.example.searchapp.R;
import com.example.searchapp.data.SearchResult;
import com.google.android.material.chip.Chip;
import com.squareup.picasso.Picasso;

import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

public class SearchResultsAdapter extends RecyclerView.Adapter<SearchResultsAdapter.ViewHolder> {
    private List<SearchResult> results = new ArrayList<>();
    private OnItemClickListener listener;

    public interface OnItemClickListener {
        void onItemClick(SearchResult result);
    }

    public void setOnItemClickListener(OnItemClickListener listener) {
        this.listener = listener;
    }

    public void setResults(List<SearchResult> newResults) {
        this.results = newResults;
        notifyDataSetChanged();
    }

    public void addResults(List<SearchResult> newResults) {
        int startPosition = results.size();
        results.addAll(newResults);
        notifyItemRangeInserted(startPosition, newResults.size());
    }

    @NonNull
    @Override
    public ViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext())
            .inflate(R.layout.item_search_result, parent, false);
        return new ViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull ViewHolder holder, int position) {
        SearchResult result = results.get(position);
        holder.bind(result);
    }

    @Override
    public int getItemCount() {
        return results.size();
    }

    class ViewHolder extends RecyclerView.ViewHolder {
        private final ImageView productImage;
        private final TextView titleText;
        private final TextView descriptionText;
        private final TextView priceText;
        private final Chip stockChip;

        public ViewHolder(@NonNull View itemView) {
            super(itemView);
            productImage = itemView.findViewById(R.id.productImage);
            titleText = itemView.findViewById(R.id.titleText);
            descriptionText = itemView.findViewById(R.id.descriptionText);
            priceText = itemView.findViewById(R.id.priceText);
            stockChip = itemView.findViewById(R.id.stockChip);

            itemView.setOnClickListener(v -> {
                int position = getAdapterPosition();
                if (position != RecyclerView.NO_POSITION && listener != null) {
                    listener.onItemClick(results.get(position));
                }
            });
        }

        public void bind(SearchResult result) {
            titleText.setText(result.getTitle());
            descriptionText.setText(result.getDescription());
            priceText.setText(String.format(Locale.US, "$%.2f", result.getPrice()));

            if (result.isInStock()) {
                stockChip.setText(R.string.in_stock);
                stockChip.setChipBackgroundColorResource(R.color.green);
            } else {
                stockChip.setText(R.string.out_of_stock);
                stockChip.setChipBackgroundColorResource(R.color.red);
            }

            // Load image with Picasso or Glide
            Picasso.get()
                .load(result.getImage())
                .placeholder(R.drawable.placeholder)
                .error(R.drawable.error)
                .into(productImage);
        }
    }
}
```

## Activity Implementation

```java
package com.example.searchapp.ui;

import android.os.Bundle;
import android.view.View;
import androidx.appcompat.app.AppCompatActivity;
import androidx.appcompat.widget.SearchView;
import androidx.lifecycle.ViewModelProvider;
import androidx.recyclerview.widget.LinearLayoutManager;
import androidx.recyclerview.widget.RecyclerView;
import com.example.searchapp.R;
import com.example.searchapp.databinding.ActivitySearchBinding;
import com.example.searchapp.ui.adapter.SearchResultsAdapter;
import com.example.searchapp.ui.viewmodel.SearchViewModel;

public class SearchActivity extends AppCompatActivity {
    private ActivitySearchBinding binding;
    private SearchViewModel viewModel;
    private SearchResultsAdapter adapter;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        binding = ActivitySearchBinding.inflate(getLayoutInflater());
        setContentView(binding.getRoot());

        viewModel = new ViewModelProvider(this).get(SearchViewModel.class);
        setupRecyclerView();
        setupSearchBar();
        observeViewModel();
    }

    private void setupRecyclerView() {
        adapter = new SearchResultsAdapter();
        binding.recyclerView.setAdapter(adapter);
        binding.recyclerView.setLayoutManager(new LinearLayoutManager(this));

        // Load more on scroll
        binding.recyclerView.addOnScrollListener(new RecyclerView.OnScrollListener() {
            @Override
            public void onScrolled(RecyclerView recyclerView, int dx, int dy) {
                LinearLayoutManager layoutManager =
                    (LinearLayoutManager) recyclerView.getLayoutManager();

                if (layoutManager != null) {
                    int lastVisiblePosition = layoutManager.findLastVisibleItemPosition();
                    int totalItemCount = layoutManager.getItemCount();

                    if (lastVisiblePosition >= totalItemCount - 3) {
                        viewModel.loadMore();
                    }
                }
            }
        });

        adapter.setOnItemClickListener(result -> {
            // Handle item click
        });
    }

    private void setupSearchBar() {
        binding.searchBar.setOnQueryTextListener(new SearchView.OnQueryTextListener() {
            @Override
            public boolean onQueryTextSubmit(String query) {
                viewModel.updateQuery(query);
                viewModel.search();
                return true;
            }

            @Override
            public boolean onQueryTextChange(String newText) {
                viewModel.updateQuery(newText);
                return true;
            }
        });
    }

    private void observeViewModel() {
        viewModel.getResults().observe(this, results -> {
            if (results != null && !results.isEmpty()) {
                adapter.setResults(results);
                binding.recyclerView.setVisibility(View.VISIBLE);
                binding.emptyView.setVisibility(View.GONE);
            } else {
                binding.recyclerView.setVisibility(View.GONE);
                binding.emptyView.setVisibility(View.VISIBLE);
            }
        });

        viewModel.getIsLoading().observe(this, isLoading -> {
            binding.progressBar.setVisibility(
                isLoading != null && isLoading ? View.VISIBLE : View.GONE
            );
        });

        viewModel.getError().observe(this, error -> {
            if (error != null && !error.isEmpty()) {
                binding.errorCard.setVisibility(View.VISIBLE);
                binding.errorText.setText(error);
            } else {
                binding.errorCard.setVisibility(View.GONE);
            }
        });

        binding.dismissButton.setOnClickListener(v -> viewModel.clearError());
        binding.retryButton.setOnClickListener(v -> viewModel.search());
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        binding = null;
    }
}
```

## Complete Application Class

```java
package com.example.searchapp;

import android.app.Application;
import com.example.searchapp.config.SearchConfig;
import com.example.searchapp.data.SearchClient;

public class SearchApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();

        try {
            SearchConfig.validate();
        } catch (IllegalArgumentException e) {
            throw new RuntimeException("Search configuration error: " + e.getMessage(), e);
        }

        // Initialize search client
        SearchClient.getInstance();
    }
}
```

## Next Steps

- [Kotlin Integration](./kotlin.md)
- [Android Setup](./setup.md)
