# Angular Components

Angular components and directives for integrating search functionality into your Angular applications. This guide covers standalone components, modules, services, and best practices.

## Table of Contents

- [Installation](#installation)
- [Module Setup](#module-setup)
- [Standalone Components](#standalone-components)
- [Search Component](#search-component)
- [Search Results Component](#search-results-component)
- [Search Filters Component](#search-filters-component)
- [Services](#services)
- [Directives](#directives)
- [Pipes](#pipes)
- [Complete Examples](#complete-examples)

## Installation

```bash
npm install @your-package/angular-search
# or
yarn add @your-package/angular-search
```

## Module Setup

### Using NgModule (Angular < 14)

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpClientModule } from '@angular/common/http';
import { SearchModule } from '@your-package/angular-search';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    HttpClientModule,
    SearchModule.forRoot({
      apiUrl: 'https://api.example.com/search',
      apiKey: 'your-api-key',
      debounceTime: 300,
      minSearchLength: 2
    })
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

### Using Standalone Components (Angular 14+)

```typescript
// main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient } from '@angular/common/http';
import { provideSearch } from '@your-package/angular-search';
import { AppComponent } from './app/app.component';

bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(),
    provideSearch({
      apiUrl: 'https://api.example.com/search',
      apiKey: 'your-api-key',
      debounceTime: 300,
      minSearchLength: 2
    })
  ]
}).catch(err => console.error(err));
```

```typescript
// app.component.ts
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { SearchBoxComponent, SearchResultsComponent } from '@your-package/angular-search';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [
    CommonModule,
    SearchBoxComponent,
    SearchResultsComponent
  ],
  template: `
    <div class="app">
      <h1>Search App</h1>
      <app-search-box
        [(query)]="searchQuery"
        (search)="handleSearch($event)">
      </app-search-box>

      <app-search-results
        [results]="results"
        [loading]="loading"
        (select)="handleSelect($event)">
      </app-search-results>
    </div>
  `
})
export class AppComponent {
  searchQuery = '';
  results: any[] = [];
  loading = false;

  handleSearch(query: string) {
    console.log('Searching for:', query);
  }

  handleSelect(result: any) {
    console.log('Selected:', result);
  }
}
```

## Standalone Components

### Basic Search Box Component

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { SearchBoxComponent } from '@your-package/angular-search';

@Component({
  selector: 'app-search',
  standalone: true,
  imports: [CommonModule, FormsModule, SearchBoxComponent],
  template: `
    <div class="search-container">
      <app-search-box
        [(query)]="query"
        [placeholder]="'Search...'"
        [loading]="isLoading"
        [debounce]="300"
        (search)="onSearch($event)"
        (clear)="onClear()">
      </app-search-box>
    </div>
  `
})
export class SearchComponent {
  query = '';
  isLoading = false;

  onSearch(query: string) {
    this.isLoading = true;
    console.log('Searching:', query);
    // Perform search
  }

  onClear() {
    this.query = '';
    console.log('Search cleared');
  }
}
```

## Search Component

### Basic Search Component

```typescript
// search-box.component.ts
import { Component, Input, Output, EventEmitter, OnInit, OnDestroy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { Subject } from 'rxjs';
import { debounceTime, distinctUntilChanged } from 'rxjs/operators';

@Component({
  selector: 'app-search-box',
  standalone: true,
  imports: [CommonModule, FormsModule],
  template: `
    <div class="search-box">
      <div class="search-input-wrapper">
        <span class="search-icon" *ngIf="!loading">
          <svg width="20" height="20" viewBox="0 0 20 20">
            <path d="M14.386 14.386l4.088 4.088-1.414 1.414-4.088-4.088A7.5 7.5 0 1 1 14.386 14.386zM8.5 14A5.5 5.5 0 1 0 8.5 3a5.5 5.5 0 0 0 0 11z"/>
          </svg>
        </span>
        <span class="loading-spinner" *ngIf="loading">
          <svg width="20" height="20" viewBox="0 0 20 20">
            <circle cx="10" cy="10" r="8" stroke="currentColor" stroke-width="2" fill="none"/>
          </svg>
        </span>

        <input
          type="text"
          [(ngModel)]="query"
          [placeholder]="placeholder"
          [disabled]="disabled"
          [maxlength]="maxLength"
          (input)="onInput($event)"
          (keyup.enter)="onEnter()"
          (focus)="onFocus()"
          (blur)="onBlur()"
          class="search-input"
        />

        <button
          *ngIf="query && clearable"
          (click)="onClearClick()"
          class="clear-button"
          type="button"
        >
          ×
        </button>
      </div>
    </div>
  `,
  styles: [`
    .search-box {
      position: relative;
      width: 100%;
    }

    .search-input-wrapper {
      position: relative;
      display: flex;
      align-items: center;
    }

    .search-icon,
    .loading-spinner {
      position: absolute;
      left: 12px;
      color: #9ca3af;
    }

    .loading-spinner svg {
      animation: spin 1s linear infinite;
    }

    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    .search-input {
      width: 100%;
      padding: 12px 40px;
      border: 1px solid #d1d5db;
      border-radius: 8px;
      font-size: 16px;
      outline: none;
      transition: border-color 0.2s;
    }

    .search-input:focus {
      border-color: #2563eb;
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
    }

    .search-input:disabled {
      background-color: #f3f4f6;
      cursor: not-allowed;
    }

    .clear-button {
      position: absolute;
      right: 12px;
      background: none;
      border: none;
      font-size: 24px;
      color: #9ca3af;
      cursor: pointer;
      padding: 0;
      width: 24px;
      height: 24px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .clear-button:hover {
      color: #374151;
    }
  `]
})
export class SearchBoxComponent implements OnInit, OnDestroy {
  @Input() query = '';
  @Input() placeholder = 'Search...';
  @Input() loading = false;
  @Input() disabled = false;
  @Input() clearable = true;
  @Input() maxLength?: number;
  @Input() minLength = 0;
  @Input() debounce = 0;
  @Input() autoFocus = false;

  @Output() queryChange = new EventEmitter<string>();
  @Output() search = new EventEmitter<string>();
  @Output() clear = new EventEmitter<void>();
  @Output() focus = new EventEmitter<void>();
  @Output() blur = new EventEmitter<void>();

  private searchSubject = new Subject<string>();

  ngOnInit() {
    // Set up debounced search
    this.searchSubject
      .pipe(
        debounceTime(this.debounce),
        distinctUntilChanged()
      )
      .subscribe(query => {
        if (query.length >= this.minLength) {
          this.search.emit(query);
        }
      });
  }

  ngOnDestroy() {
    this.searchSubject.complete();
  }

  onInput(event: Event) {
    const target = event.target as HTMLInputElement;
    this.query = target.value;
    this.queryChange.emit(this.query);

    if (this.debounce > 0) {
      this.searchSubject.next(this.query);
    } else if (this.query.length >= this.minLength) {
      this.search.emit(this.query);
    }
  }

  onEnter() {
    if (this.query.length >= this.minLength) {
      this.search.emit(this.query);
    }
  }

  onClearClick() {
    this.query = '';
    this.queryChange.emit(this.query);
    this.clear.emit();
  }

  onFocus() {
    this.focus.emit();
  }

  onBlur() {
    this.blur.emit();
  }
}
```

### Advanced Search Component with Template

```typescript
// advanced-search.component.ts
import { Component, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { SearchService } from './search.service';

interface SearchResult {
  id: string;
  title: string;
  description: string;
  url: string;
  category: string;
  tags: string[];
}

@Component({
  selector: 'app-advanced-search',
  standalone: true,
  imports: [CommonModule, FormsModule],
  templateUrl: './advanced-search.component.html',
  styleUrls: ['./advanced-search.component.css']
})
export class AdvancedSearchComponent implements OnInit {
  query = '';
  results: SearchResult[] = [];
  loading = false;
  error: string | null = null;
  totalResults = 0;
  currentPage = 1;
  perPage = 20;

  filters = {
    category: '',
    tags: [] as string[],
    sortBy: 'relevance'
  };

  categories = ['Documentation', 'API', 'Tutorial', 'Blog'];
  availableTags = ['vue', 'angular', 'react', 'typescript'];

  constructor(private searchService: SearchService) {}

  ngOnInit() {
    // Initialize from URL query params if needed
  }

  onSearch(query: string) {
    this.query = query;
    this.currentPage = 1;
    this.performSearch();
  }

  async performSearch() {
    if (!this.query) return;

    this.loading = true;
    this.error = null;

    try {
      const response = await this.searchService.search({
        query: this.query,
        page: this.currentPage,
        perPage: this.perPage,
        filters: this.filters
      });

      this.results = response.results;
      this.totalResults = response.total;
    } catch (err: any) {
      this.error = err.message || 'Search failed';
    } finally {
      this.loading = false;
    }
  }

  onFilterChange() {
    this.currentPage = 1;
    this.performSearch();
  }

  onPageChange(page: number) {
    this.currentPage = page;
    this.performSearch();
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  onResultClick(result: SearchResult) {
    // Track analytics
    this.searchService.trackClick({
      query: this.query,
      resultId: result.id,
      position: this.results.indexOf(result) + 1
    });

    // Navigate
    window.location.href = result.url;
  }

  clearSearch() {
    this.query = '';
    this.results = [];
    this.error = null;
    this.currentPage = 1;
    this.filters = {
      category: '',
      tags: [],
      sortBy: 'relevance'
    };
  }

  get totalPages(): number {
    return Math.ceil(this.totalResults / this.perPage);
  }

  get hasResults(): boolean {
    return this.results.length > 0;
  }
}
```

```html
<!-- advanced-search.component.html -->
<div class="search-page">
  <header class="search-header">
    <h1>Search Documentation</h1>
    <app-search-box
      [(query)]="query"
      [placeholder]="'Search for anything...'"
      [debounce]="300"
      [loading]="loading"
      (search)="onSearch($event)">
    </app-search-box>
  </header>

  <div class="search-content">
    <!-- Sidebar with filters -->
    <aside class="search-sidebar">
      <div class="filter-section">
        <h3>Category</h3>
        <select [(ngModel)]="filters.category" (change)="onFilterChange()">
          <option value="">All Categories</option>
          <option *ngFor="let cat of categories" [value]="cat">
            {{ cat }}
          </option>
        </select>
      </div>

      <div class="filter-section">
        <h3>Tags</h3>
        <label *ngFor="let tag of availableTags" class="tag-checkbox">
          <input
            type="checkbox"
            [checked]="filters.tags.includes(tag)"
            (change)="toggleTag(tag)"
          />
          {{ tag }}
        </label>
      </div>

      <div class="filter-section">
        <h3>Sort By</h3>
        <select [(ngModel)]="filters.sortBy" (change)="onFilterChange()">
          <option value="relevance">Relevance</option>
          <option value="date">Date</option>
          <option value="title">Title</option>
        </select>
      </div>

      <button (click)="clearSearch()" class="btn-clear">
        Clear All Filters
      </button>
    </aside>

    <!-- Main results area -->
    <main class="search-main">
      <!-- Loading state -->
      <div *ngIf="loading" class="loading">
        <div class="spinner"></div>
        <p>Searching...</p>
      </div>

      <!-- Error state -->
      <div *ngIf="error && !loading" class="error">
        <p>{{ error }}</p>
        <button (click)="performSearch()">Retry</button>
      </div>

      <!-- Results -->
      <div *ngIf="hasResults && !loading && !error">
        <div class="results-info">
          <p>Found {{ totalResults }} results for "{{ query }}"</p>
        </div>

        <div class="results-list">
          <article
            *ngFor="let result of results"
            class="result-item"
            (click)="onResultClick(result)"
          >
            <div class="result-header">
              <h2>{{ result.title }}</h2>
              <span class="result-category">{{ result.category }}</span>
            </div>
            <p class="result-description">{{ result.description }}</p>
            <div class="result-tags">
              <span *ngFor="let tag of result.tags" class="tag">
                {{ tag }}
              </span>
            </div>
          </article>
        </div>

        <!-- Pagination -->
        <div class="pagination" *ngIf="totalPages > 1">
          <button
            (click)="onPageChange(currentPage - 1)"
            [disabled]="currentPage === 1"
          >
            Previous
          </button>

          <span class="page-info">
            Page {{ currentPage }} of {{ totalPages }}
          </span>

          <button
            (click)="onPageChange(currentPage + 1)"
            [disabled]="currentPage === totalPages"
          >
            Next
          </button>
        </div>
      </div>

      <!-- Empty state -->
      <div *ngIf="!hasResults && !loading && !error && query" class="empty">
        <h3>No results found</h3>
        <p>Try adjusting your search or filters</p>
        <button (click)="clearSearch()">Clear Search</button>
      </div>
    </main>
  </div>
</div>
```

## Search Results Component

```typescript
// search-results.component.ts
import { Component, Input, Output, EventEmitter, TemplateRef } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-search-results',
  standalone: true,
  imports: [CommonModule],
  template: `
    <div class="search-results">
      <!-- Loading state -->
      <div *ngIf="loading" class="loading-state">
        <ng-container *ngIf="loadingTemplate; else defaultLoading">
          <ng-container *ngTemplateOutlet="loadingTemplate"></ng-container>
        </ng-container>
        <ng-template #defaultLoading>
          <div class="spinner"></div>
          <p>Loading...</p>
        </ng-template>
      </div>

      <!-- Error state -->
      <div *ngIf="error && !loading" class="error-state">
        <ng-container *ngIf="errorTemplate; else defaultError">
          <ng-container *ngTemplateOutlet="errorTemplate; context: { $implicit: error }"></ng-container>
        </ng-container>
        <ng-template #defaultError>
          <p class="error-message">{{ error }}</p>
        </ng-template>
      </div>

      <!-- Results list -->
      <div *ngIf="!loading && !error && results.length > 0" class="results-list">
        <ng-container *ngFor="let result of results; let i = index">
          <ng-container *ngIf="resultTemplate; else defaultResult">
            <ng-container *ngTemplateOutlet="resultTemplate; context: { $implicit: result, index: i }"></ng-container>
          </ng-container>
          <ng-template #defaultResult>
            <div class="result-item" (click)="onResultClick(result)">
              <h3>{{ result.title }}</h3>
              <p>{{ result.description }}</p>
            </div>
          </ng-template>
        </ng-container>
      </div>

      <!-- Empty state -->
      <div *ngIf="!loading && !error && results.length === 0" class="empty-state">
        <ng-container *ngIf="emptyTemplate; else defaultEmpty">
          <ng-container *ngTemplateOutlet="emptyTemplate"></ng-container>
        </ng-container>
        <ng-template #defaultEmpty>
          <p>{{ emptyMessage }}</p>
        </ng-template>
      </div>
    </div>
  `,
  styles: [`
    .search-results {
      width: 100%;
    }

    .loading-state,
    .error-state,
    .empty-state {
      text-align: center;
      padding: 3rem;
    }

    .spinner {
      width: 40px;
      height: 40px;
      border: 4px solid #f3f4f6;
      border-top-color: #2563eb;
      border-radius: 50%;
      animation: spin 1s linear infinite;
      margin: 0 auto 1rem;
    }

    @keyframes spin {
      to { transform: rotate(360deg); }
    }

    .results-list {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .result-item {
      padding: 1.5rem;
      background: white;
      border: 1px solid #e5e7eb;
      border-radius: 0.5rem;
      cursor: pointer;
      transition: all 0.2s;
    }

    .result-item:hover {
      border-color: #2563eb;
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    }

    .result-item h3 {
      margin: 0 0 0.5rem 0;
      color: #2563eb;
    }

    .result-item p {
      margin: 0;
      color: #6b7280;
    }

    .error-message {
      color: #dc2626;
    }
  `]
})
export class SearchResultsComponent {
  @Input() results: any[] = [];
  @Input() loading = false;
  @Input() error: string | null = null;
  @Input() emptyMessage = 'No results found';
  @Input() resultTemplate?: TemplateRef<any>;
  @Input() loadingTemplate?: TemplateRef<any>;
  @Input() errorTemplate?: TemplateRef<any>;
  @Input() emptyTemplate?: TemplateRef<any>;

  @Output() select = new EventEmitter<any>();

  onResultClick(result: any) {
    this.select.emit(result);
  }
}
```

## Search Filters Component

```typescript
// search-filters.component.ts
import { Component, Input, Output, EventEmitter } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-search-filters',
  standalone: true,
  imports: [CommonModule, FormsModule],
  template: `
    <div class="search-filters">
      <h3>Filters</h3>

      <div class="filter-group" *ngIf="categories.length > 0">
        <label>Category</label>
        <select [(ngModel)]="selectedCategory" (change)="onFilterChange()">
          <option value="">All Categories</option>
          <option *ngFor="let cat of categories" [value]="cat">
            {{ cat }}
          </option>
        </select>
      </div>

      <div class="filter-group" *ngIf="tags.length > 0">
        <label>Tags</label>
        <div class="tag-list">
          <label *ngFor="let tag of tags" class="tag-checkbox">
            <input
              type="checkbox"
              [checked]="selectedTags.includes(tag)"
              (change)="toggleTag(tag)"
            />
            {{ tag }}
          </label>
        </div>
      </div>

      <div class="filter-group" *ngIf="sortOptions.length > 0">
        <label>Sort By</label>
        <select [(ngModel)]="sortBy" (change)="onFilterChange()">
          <option *ngFor="let option of sortOptions" [value]="option.value">
            {{ option.label }}
          </option>
        </select>
      </div>

      <div class="filter-actions">
        <button (click)="clearFilters()" class="btn-clear">
          Clear Filters
        </button>
      </div>
    </div>
  `,
  styles: [`
    .search-filters {
      padding: 1.5rem;
      background: white;
      border: 1px solid #e5e7eb;
      border-radius: 0.5rem;
    }

    .search-filters h3 {
      margin: 0 0 1rem 0;
    }

    .filter-group {
      margin-bottom: 1.5rem;
    }

    .filter-group label {
      display: block;
      margin-bottom: 0.5rem;
      font-weight: 600;
      color: #374151;
    }

    .filter-group select {
      width: 100%;
      padding: 0.5rem;
      border: 1px solid #d1d5db;
      border-radius: 0.375rem;
    }

    .tag-list {
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
    }

    .tag-checkbox {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      cursor: pointer;
    }

    .tag-checkbox input {
      cursor: pointer;
    }

    .btn-clear {
      width: 100%;
      padding: 0.5rem;
      background: #ef4444;
      color: white;
      border: none;
      border-radius: 0.375rem;
      cursor: pointer;
    }

    .btn-clear:hover {
      background: #dc2626;
    }
  `]
})
export class SearchFiltersComponent {
  @Input() categories: string[] = [];
  @Input() tags: string[] = [];
  @Input() sortOptions: Array<{ value: string; label: string }> = [];

  @Output() filterChange = new EventEmitter<any>();

  selectedCategory = '';
  selectedTags: string[] = [];
  sortBy = 'relevance';

  toggleTag(tag: string) {
    const index = this.selectedTags.indexOf(tag);
    if (index > -1) {
      this.selectedTags.splice(index, 1);
    } else {
      this.selectedTags.push(tag);
    }
    this.onFilterChange();
  }

  onFilterChange() {
    this.filterChange.emit({
      category: this.selectedCategory,
      tags: this.selectedTags,
      sortBy: this.sortBy
    });
  }

  clearFilters() {
    this.selectedCategory = '';
    this.selectedTags = [];
    this.sortBy = 'relevance';
    this.onFilterChange();
  }
}
```

## Services

### Search Service

```typescript
// search.service.ts
import { Injectable } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';
import { Observable, BehaviorSubject } from 'rxjs';
import { map, catchError } from 'rxjs/operators';

export interface SearchOptions {
  query: string;
  page?: number;
  perPage?: number;
  filters?: any;
}

export interface SearchResponse {
  results: any[];
  total: number;
  page: number;
}

@Injectable({
  providedIn: 'root'
})
export class SearchService {
  private apiUrl = 'https://api.example.com/search';
  private searchHistory$ = new BehaviorSubject<string[]>([]);

  constructor(private http: HttpClient) {
    this.loadHistory();
  }

  search(options: SearchOptions): Observable<SearchResponse> {
    let params = new HttpParams()
      .set('q', options.query)
      .set('page', options.page?.toString() || '1')
      .set('perPage', options.perPage?.toString() || '20');

    if (options.filters) {
      Object.keys(options.filters).forEach(key => {
        if (options.filters[key]) {
          params = params.set(key, options.filters[key]);
        }
      });
    }

    // Add to history
    this.addToHistory(options.query);

    return this.http.get<SearchResponse>(this.apiUrl, { params }).pipe(
      map(response => ({
        results: response.results,
        total: response.total,
        page: response.page
      })),
      catchError(error => {
        console.error('Search error:', error);
        throw error;
      })
    );
  }

  getSuggestions(query: string): Observable<string[]> {
    const params = new HttpParams().set('q', query);
    return this.http.get<string[]>(`${this.apiUrl}/suggestions`, { params });
  }

  trackClick(data: any): void {
    this.http.post('/api/analytics/click', data).subscribe({
      error: err => console.error('Analytics error:', err)
    });
  }

  getHistory(): Observable<string[]> {
    return this.searchHistory$.asObservable();
  }

  private addToHistory(query: string): void {
    const history = this.searchHistory$.value;
    if (!history.includes(query)) {
      const newHistory = [query, ...history].slice(0, 10);
      this.searchHistory$.next(newHistory);
      localStorage.setItem('searchHistory', JSON.stringify(newHistory));
    }
  }

  private loadHistory(): void {
    const stored = localStorage.getItem('searchHistory');
    if (stored) {
      this.searchHistory$.next(JSON.parse(stored));
    }
  }

  clearHistory(): void {
    this.searchHistory$.next([]);
    localStorage.removeItem('searchHistory');
  }
}
```

## Directives

### Highlight Directive

```typescript
// highlight.directive.ts
import { Directive, ElementRef, Input, OnChanges, Renderer2 } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true
})
export class HighlightDirective implements OnChanges {
  @Input() appHighlight = '';
  @Input() searchQuery = '';
  @Input() highlightClass = 'highlight';

  constructor(
    private el: ElementRef,
    private renderer: Renderer2
  ) {}

  ngOnChanges() {
    if (!this.searchQuery) {
      this.el.nativeElement.innerHTML = this.appHighlight;
      return;
    }

    const regex = new RegExp(`(${this.escapeRegex(this.searchQuery)})`, 'gi');
    const highlighted = this.appHighlight.replace(
      regex,
      `<mark class="${this.highlightClass}">$1</mark>`
    );

    this.el.nativeElement.innerHTML = highlighted;
  }

  private escapeRegex(str: string): string {
    return str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  }
}
```

## Pipes

### Highlight Pipe

```typescript
// highlight.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';
import { DomSanitizer, SafeHtml } from '@angular/platform-browser';

@Pipe({
  name: 'highlight',
  standalone: true
})
export class HighlightPipe implements PipeTransform {
  constructor(private sanitizer: DomSanitizer) {}

  transform(text: string, search: string): SafeHtml {
    if (!search) {
      return text;
    }

    const regex = new RegExp(`(${this.escapeRegex(search)})`, 'gi');
    const highlighted = text.replace(regex, '<mark>$1</mark>');

    return this.sanitizer.bypassSecurityTrustHtml(highlighted);
  }

  private escapeRegex(str: string): string {
    return str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  }
}
```

## Complete Examples

### Full Search Application

```typescript
// app.component.ts
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule } from '@angular/router';
import { SearchBoxComponent } from './components/search-box.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule, RouterModule, SearchBoxComponent],
  template: `
    <div class="app">
      <header class="header">
        <h1>Documentation Search</h1>
        <app-search-box
          [(query)]="headerSearch"
          [placeholder]="'Quick search...'"
          (search)="handleHeaderSearch($event)">
        </app-search-box>
      </header>

      <main class="main">
        <router-outlet></router-outlet>
      </main>

      <footer class="footer">
        <p>&copy; 2024 My Company</p>
      </footer>
    </div>
  `,
  styles: [`
    .app {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    .header {
      padding: 1.5rem;
      background: white;
      border-bottom: 1px solid #e5e7eb;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .header h1 {
      margin: 0;
    }

    .header app-search-box {
      width: 400px;
    }

    .main {
      flex: 1;
      padding: 2rem;
    }

    .footer {
      padding: 1rem;
      background: #f9fafb;
      text-align: center;
    }
  `]
})
export class AppComponent {
  headerSearch = '';

  handleHeaderSearch(query: string) {
    // Navigate to search page or perform quick search
    console.log('Header search:', query);
  }
}
```

## See Also

- [Angular Documentation](https://angular.io)
- [RxJS Documentation](https://rxjs.dev)
- [API Reference](/api/reference.md)
