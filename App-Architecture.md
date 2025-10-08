flowchart LR
  %% Layers
  subgraph UI[UI Layer (Jetpack Compose)]
    FeedScreen
    SearchScreen
    AddPostScreen
    UserProfileScreen
  end

  subgraph VM[Presentation (ViewModels)]
    FeedViewModel
    %% Add other VMs as they appear (SearchViewModel, ProfileViewModel, etc.)
  end

  subgraph Data[Data Layer (Repositories + Providers)]
    FeedRepository[(FeedRepository)]
    FeedRepositoryProvider
    FeedRepositoryFirestore

    UserRepository[(UserRepository)]
    UserRepositoryFirestore

    ItemsRepository[(ItemsRepository)]
    ItemsRepositoryFirestore
  end

  subgraph Models[Models]
    OutfitPost[[OutfitPost]]
    User[[User]]
    Friend[[Friend]]
  end

  subgraph Backend[Backend (Firebase)]
    Firestore[(Cloud Firestore)]
    Auth[(Firebase Auth)]
  end

  %% UI <-> VM
  FeedScreen -->|observes StateFlow| FeedViewModel
  SearchScreen -.-> FeedViewModel
  AddPostScreen -.-> FeedViewModel
  UserProfileScreen -.-> FeedViewModel

  %% VM -> Data
  FeedViewModel --> FeedRepositoryProvider --> FeedRepository
  FeedRepository --> FeedRepositoryFirestore

  %% Other repos (present/future)
  UserRepositoryFirestore --> Auth
  UserRepositoryFirestore --> Firestore
  ItemsRepositoryFirestore --> Firestore

  %% Feed repo -> backend
  FeedRepositoryFirestore -->|posts/{id} (orderBy timestamp)| Firestore

  %% Models usage
  FeedViewModel -.uses.-> OutfitPost
  FeedRepository -.returns.-> OutfitPost
  UserRepository -.returns.-> User
  User -->|1..*| Friend
