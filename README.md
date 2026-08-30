# TMDB Movie Application 🎬

A modern, responsive, and feature-complete 3-screen Flutter application powered by **The Movie Database (TMDB) API**. Built with production-ready architecture, robust offline support, smooth hero animations, dynamic light/dark theming, and comprehensive state management using **Provider** and **GoRouter**.

---

## 📱 Features & Screens

### 1. 🌟 Trending Movies Feed (Screen 1)
- **Time Window Filter**: Switch seamlessly between **Today** and **This Week** trending movies.
- **Featured Hero Banner**: Prominent backdrop and title presentation for top trending titles.
- **Dynamic List**: Built using `ListView.builder` with movie posters, ratings, release years, and genre badges.
- **Infinite Scrolling**: Smooth page-by-page pagination up to TMDB limits.
- **Pull-to-Refresh**: Native `RefreshIndicator` support.
- **Resilient UI States**: Shimmer loading placeholders (`MovieShimmerList`), empty state fallbacks, and error views with one-tap retry.

### 2. 🔍 Movie Search & Discovery (Screen 2)
- **Debounced Search**: 500ms debounce timer for performant live search without overloading API rate limits.
- **Instant Clear & Reset**: Fast query reset and auto-cancelation of active queries.
- **States**: Interactive idle state, shimmer loading, empty result handling ("No movies found"), and error retry.
- **Infinite Pagination**: Load subsequent search pages automatically on scroll.

### 3. 🔖 Offline Watchlist (Screen 3)
- **100% Offline Accessible**: Watchlist data is serialized and stored locally via `SharedPreferences`.
- **Instant Feedback**: Quick bookmark toggle directly from list tiles or detail screens.
- **Swipe-to-Remove**: `Dismissible` swipe gestures with snackbar **Undo** action.
- **Empty State**: Friendly illustration and "Explore Trending" quick navigation when empty.

### 4. 📽️ Rich Movie Details
- **Hardware Notch & Cutout Handling**: Fully safe layouts with floating back buttons adapted to device safe areas.
- **Hero Transitions**: Smooth image transitions for posters and backdrops across route navigation.
- **Trailers & Videos**: One-tap YouTube trailer playback via `url_launcher`.
- **Cast Carousel**: Horizontal `ListView.builder` displaying actors, character names, and avatars.
- **Box Office Stats**: Formatted runtime (`2h 28m`), release dates, budget, revenue, and tagline info.
- **Genre Tags & Overview**: Clean typographic layout with TMDB genre tags.

### 5. 🎨 Theming & Connectivity System
- **Dark, Light & System Themes**: Material 3 cinema-inspired dark palette and clean light palette with persistent theme settings.
- **Live Connectivity Listener**: Non-intrusive offline status banner dynamically powered by `connectivity_plus`.

---

## 🏗️ Architecture & Project Structure

```
lib/
├── core/
│   ├── constants/       # API endpoints, image URLs, app timeouts & keys
│   ├── errors/          # Custom ApiException & status code parsers
│   ├── providers/       # ThemeProvider, WatchlistProvider, ConnectivityProvider
│   ├── router/          # GoRouter with StatefulShellRoute bottom navigation
│   └── services/        # ApiService (Dio), GenreService, StorageService
├── data/
│   └── models/          # MovieModel, MovieDetailModel, CastModel, VideoModel, etc.
├── features/
│   ├── movie_detail/    # Detail screen, controllers & sub-widgets (cast, stats, video)
│   ├── search/          # Search screen & SearchMoviesProvider
│   ├── shell/           # MainShellScreen with NavigationBar
│   ├── trending/        # Trending screen & TrendingMoviesProvider
│   └── watchlist/       # Watchlist screen
├── utilities/
│   ├── extention.dart   # BuildContext & Theme extensions
│   ├── themes/          # Colors, typography, spacing, radii & ThemeData
│   └── util.dart        # URL launcher helpers, currency & date formatters
├── widgets/
│   ├── buttons/         # WatchlistToggleButton
│   ├── cards/           # MovieCard, MovieListTile, CastCard, TrendingBannerCard
│   ├── dialogs/         # ThemeSelectionDialog
│   ├── inputs/          # AppSearchBar
│   ├── layout/          # CustomAppBar, SafeScaffold
│   ├── media/           # CachedMoviePoster, CachedBackdropImage, CastAvatar
│   ├── misc/            # GenreChip, RatingBadge, OfflineBanner
│   └── states/          # EmptyStateView, ErrorStateView, ShimmerLoading
└── main.dart            # Application root binding & multi-provider initialization
```

---

## 🚀 Getting Started

### Prerequisites
- **Flutter SDK**: `>= 3.32.0` (Tested on Flutter 3.44+)
- **Dart SDK**: `>= 3.8.0` (Tested on Dart 3.12+)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/ZanyarAzad/movie_application.git
   cd movie_application
   ```

2. **Install dependencies**:
   ```bash
   flutter pub get
   ```

3. **Configure TMDB API Token (Optional)**:
   By default, the app contains a fallback token for evaluation. To run with your custom TMDB API Read Access Token:
   ```bash
   flutter run --dart-define=TMDB_API_TOKEN="YOUR_TMDB_BEARER_TOKEN"
   ```

4. **Run the Application**:
   ```bash
   flutter run
   ```

---

## 🧪 Testing & Analysis

- **Run Static Analysis**:
  ```bash
  flutter analyze
  ```
- **Run Unit & Widget Tests**:
  ```bash
  flutter test
  ```

---