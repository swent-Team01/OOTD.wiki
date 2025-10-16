Our app uses an architecture based off of the [Android App Architecture](https://developer.android.com/topic/architecture/intro). We use the MVVM model (Model-View-ViewModel) whose key components in our implementation are (at the time of M1):

• View (UI layer) — Jetpack Compose screens (Feed, Search, Profile, Add/Edit Items, Sign-In/Register) 
hosted by a single NavHost. Screens observe immutable UiState and send user events back up. 
No direct Firebase/Firestore calls.

• ViewModel — One per feature (e.g., FeedViewModel, UserSearchViewModel, AuthViewModel). 
Holds state (StateFlow), handles events, launches coroutines, and delegates work to use 
cases/repositories. Android-free logic; DI-ready.

• Domain (thin for now) — Simple use cases like FilterFeed, SearchUsers, GetItem, SignInWithGoogle, 
encapsulating business rules as plain Kotlin, easy to unit test.

• Data/Model — Repositories expose a clean API and hide data sources: Firebase Auth 
(via Credential Manager) and Firestore (users, posts; protected by rules).



Below is the diagram of our architecture at the time of the first milestone M1 (17.10.2025) as well as a direct link to access the Excalidraw file: 

<img width="1037" height="542" alt="Screenshot 2025-10-16 at 20 06 54" src="https://github.com/user-attachments/assets/76844511-2eaf-4177-aeec-55050e13fa68" />


[Escalidraw](https://excalidraw.com/#json=Ev5lbybklqR8mfD2yHDfy,XX1X2iP2-T5od7TwVNJ3cQ) 