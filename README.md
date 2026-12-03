# SMD_oral_questions
1. val vs var: val is read-only. 
Once you assign it, you can't reassign it, like final in Java. var can be reassigned. 
A val can still point to an object that changes inside, like a MutableList.
2. Extension function: It adds a new function to an existing class without inheriting from it or changing its code. 
Example: fun String.shout() = uppercase() + "!".
It is resolved at compile time and can't reach private members.
3. Why classes are final by default: This follows the "design for inheritance or forbid it" rule from Effective Java. Subclasses can't accidentally break a class that wasn't built to be extended. You must mark a class open to allow inheritance.

4. What Android Studio bundles: A code editor, the Gradle build system, the SDK Manager, the emulator (AVD Manager), a debugger, profilers, Logcat, Layout Inspector, Compose Preview, and Git integration. It is all one IDE built on IntelliJ.
5. Version control: A system like Git that records changes to files over time. You can see the history, go back to older versions, work on branches, and work with others without overwriting each other's work.
6. Merge conflict: It happens when two branches change the same lines of a file, or one branch edits a file the other deleted. Git can't decide which version to keep, so a person has to choose and then commit the result.
7. Reviewer vs assignee: The reviewer checks the code and approves it or asks for changes. The assignee is responsible for the pull request and drives it to being merged, which usually means the author.
8. Activity lifecycle callbacks: onCreate, onStart, onResume, onPause, onStop, onRestart, onDestroy.
9. Material Design 3: Google's latest design system, also called "Material You". It brings dynamic color taken from the wallpaper, updated components, typography and shape scales, and better accessibility. In Compose you use it through MaterialTheme from androidx.compose.material3.
10. WindowSizeClass: It sorts the screen width and height into Compact, Medium and Expanded. You use it to build adaptive layouts for phones, foldables and tablets, for example a bottom bar on a phone and a navigation rail on a tablet.
11. remember vs rememberSaveable: remember keeps a value across recompositions but loses it when the configuration changes (like rotation) or the process dies. rememberSaveable also survives those, because it stores the value in the saved instance state Bundle.
12. Unidirectional data flow: State flows down from the ViewModel to the UI, and events flow up from the UI to the ViewModel. The UI never changes state directly. This makes the app easier to predict and test.
13. Four UI patterns: MVC, MVP, MVVM, MVI. Check this one against your notes, since your course may have listed a different four.
14. Clean architecture layers:
Presentation: UI and ViewModels.
Domain: use cases, entities and repository interfaces. It is pure Kotlin.
Data: repository implementations plus data sources like the network API and Room.

Dependencies point inward, toward the domain.

15. Three phases of a Compose frame:
Composition: decides what UI to show.
Layout: measures and places each element.
Drawing: renders the pixels.

16. inline: The compiler copies the function body, along with any lambda arguments, into each place it's called. This removes the cost of lambda objects. It also allows non-local return and reified type parameters.
17. Sealed class or interface: It limits which subclasses can exist, and they must all be known at compile time in the same module and package. A when over it can be exhaustive with no else. A common use is UiState with Loading, Success and Error.
18. Side effect in Compose: Any change to state outside the scope of a composable function, such as logging, navigating, showing a snackbar, or starting a network call. Composables can rerun at any time, so side effects belong in effect APIs like LaunchedEffect, SideEffect and DisposableEffect.
19. DisposableEffect and onDispose: DisposableEffect is for effects that need cleanup. onDispose runs when the composable leaves the composition or when its key changes. You use it to unregister listeners, remove observers, or release resources.

20. Types of permissions:
Install-time: normal and signature permissions, granted automatically.
Runtime: dangerous permissions such as camera and location. The user must approve them while the app runs (Android 6 and later).
Special: for example SYSTEM_ALERT_WINDOW. The user turns them on in Settings.
21. Where permissions are declared: In AndroidManifest.xml with <uses-permission android:name="..."/>. Runtime permissions also have to be requested in code, for example with ActivityResultContracts.RequestPermission.

22. Coroutine: A lightweight, suspendable unit of work for asynchronous code that reads like normal sequential code. It can suspend without blocking a thread, and it runs inside a CoroutineScope (structured concurrency).
23. Main dispatchers:
Dispatchers.Main: the UI thread.
Dispatchers.IO: network and disk work.
Dispatchers.Default: heavy CPU work.
Dispatchers.Unconfined: rarely used.
24. Retrofit: A type-safe HTTP client from Square. You describe the API as an interface with annotations like @GET and @POST. Retrofit generates the code and turns the JSON into objects through a converter such as Gson, Moshi or kotlinx.serialization.
25. OkHttp and Retrofit: OkHttp is the low-level HTTP client. It handles connections, caching and interceptors (for example logging or auth headers). Retrofit is built on top of OkHttp and uses it to send the actual requests.
26. Room: Jetpack's library on top of SQLite. Its main parts are @Entity, @Dao and @Database. It checks SQL queries at compile time and supports coroutines and Flow.
27. TypeConverter: Room can only store simple types. A @TypeConverter turns a custom type, like Date or a List, into a type Room can store, like Long or String, and back again. You register it with @TypeConverters on the database.
28. Dependency injection: A class gets its dependencies from outside instead of creating them itself. This makes code loosely coupled, easier to test because you can swap in fakes, and easier to reuse.
29. @HiltAndroidApp: You put it on the Application class. It starts Hilt's code generation and creates the app-level dependency container, the root component that other components attach to.
30. Providing Room with Hilt:
kotlin
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, "app_db").build()

    @Provides
    fun provideUserDao(db: AppDatabase): UserDao = db.userDao()
}

The database is a singleton, so there is one instance for the whole app. The DAO comes from that database, and Hilt injects it wherever it's needed.
