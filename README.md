Compose Performance
===================

* [Best Practices](#best-practices)
* [List Optimization](#list-optimization)
* [Modifier Optimization](#modifier-optimization)
* [Image Optimization](#image-optimization)

# Best Practices

## Use remember to minimize expensive calculations

https://developer.android.com/jetpack/compose/performance/bestpractices#use-remember

Don't do this:

```kotlin
@Composable
fun ContactList(
    contacts: List<Contact>,
    comparator: Comparator<Contact>,
    modifier: Modifier = Modifier
) {
    LazyColumn(modifier) {
// DON’T DO THIS
        items(contacts.sortedWith(comparator)) { contact ->
// ...
        }
    }
}
```

Do this instead:

```kotlin
@Composable
fun ContactList(
    contacts: List<Contact>,
    comparator: Comparator<Contact>,
    modifier: Modifier = Modifier
) {
    val sortedContacts = remember(contacts, comparator) {
        contacts.sortedWith(comparator)
    }

    LazyColumn(modifier) {
        items(sortedContacts) {
            // ...
        }
    }
}
```

## Use derivedStateOf to limit recompositions

https://developer.android.com/jetpack/compose/performance/bestpractices#use-derivedstateof

Don't do this:

```kotlin
val listState = rememberLazyListState()

LazyColumn(state = listState) {
    // ...
}

val showButton = listState.firstVisibleItemIndex > 0

AnimatedVisibility(visible = showButton) {
    ScrollToTopButton()
}
```

Do this instead:

```kotlin
val listState = rememberLazyListState()

LazyColumn(state = listState) {
    // ...
}

val showButton by remember {
    derivedStateOf {
        listState.firstVisibleItemIndex > 0
    }
}

AnimatedVisibility(visible = showButton) {
    ScrollToTopButton()
}
```

## Defer reads as long as possible

https://developer.android.com/jetpack/compose/performance/bestpractices#defer-reads

Don't do this:

```kotlin
@Composable
fun SnackDetail() {
    // ...

    Box(Modifier.fillMaxSize()) { // Recomposition Scope Start
        val scroll = rememberScrollState(0)
        // ...
        Title(snack, scroll.value)
        // ...
    } // Recomposition Scope End
}

@Composable
private fun Title(snack: Snack, scroll: Int) {
    // ...
    val offset = with(LocalDensity.current) { scroll.toDp() }

    Column(
        modifier = Modifier
            .offset(y = offset)
    ) {
        // ...
    }
}
```

Do this instead:

```kotlin
@Composable
fun SnackDetail() {
    // ...
    Box(Modifier.fillMaxSize()) { // Recomposition Scope Start
        val scroll = rememberScrollState(0)
        // ...
        Title(snack) { scroll.value }
        // ...
    } // Recomposition Scope End
}

@Composable
private fun Title(snack: Snack, scrollProvider: () -> Int) {
    // ...
    val offset = with(LocalDensity.current) { scrollProvider().toDp() }
    Column(
        modifier = Modifier
            .offset(y = offset)
    ) {
        // ...
    }
}
```

## Use immutable objects

https://developer.android.com/jetpack/compose/performance/stability#mutable-objects
https://developer.android.com/jetpack/compose/performance/stability/fix#make-class

Don't do this:

```kotlin
data class Contact(var name: String, var number: String)
```

Do this instead:

```kotlin
data class Contact(val name: String, val number: String)

@Composable
fun ContactRow(contact: Contact, modifier: Modifier = Modifier) {
    var selected by remember { mutableStateOf(false) }

    Row(modifier) {
        ContactDetails(contact)
        ToggleButton(selected, onToggled = { selected = !selected })
    }
}
```

## Don't use lambdas in data class ui models, follow equals/hashcocde contract

Don't do this:

```kotlin
data class ItemModel(
    val id: String,
    val itemNameRes: Int,
    val buttonText: String,
    val onItemClick: () -> Unit, // Don't do this
)

@Composable
fun ButtonWithText(
    modifier: Modifier = Modifier,
    itemModel: ItemModel,
) {
    Column(modifier = modifier) {
        Text(stringResource(id = itemModel.itemNameRes))
        Button(
            onClick = itemModel.onItemClick, // Don't do this
        ) {
            Text(itemModel.buttonText)
        }
    }
}
```

Do this instead:

```kotlin
data class ItemModel(
    val id: String,
    val itemNameRes: Int,
    val buttonText: String,
)

@Composable
fun ButtonWithText(
    modifier: Modifier = Modifier,
    itemModel: ItemModel,
    onItemClick: (String) -> Unit, // Pass the id or other relevant data
) {
    Column(modifier = modifier) {
        Text(stringResource(id = itemModel.itemNameRes))
        Button(
            onClick = { onItemClick(itemModel.id) }, // Use the passed lambda
        ) {
            Text(itemModel.buttonText)
        }
    }
}
```

## Immutable collections

https://developer.android.com/jetpack/compose/performance/stability/fix#immutable-collections

Don't do this:

```kotlin
@Composable
fun ContactList(contacts: MutableList<Contact>) {
    // ...
}
```

Do this instead, if you use stability configuration file:

```kotlin
@Composable
fun ContactList(contacts: List<Contact>) {
    // ...
}
```

Do this instead, if you use immutable collections library:

```kotlin
@Composable
fun ContactList(contacts: ImmutableList<Contact>) {
    // ...
}
```

## Use wrapper class and @Immutable for types from other modules without Compose Compiler

https://developer.android.com/jetpack/compose/performance/stability/fix#multiple-modules,
https://developer.android.com/jetpack/compose/performance/stability/fix#modules-solution

Don't do this:

```kotlin
@Composable
fun ContactRow(contact: ExternalContact) { // ExternalContact is from another module without Compose Compiler
    // ...
}
```

Do this instead:

```kotlin
@Immutable
data class ContactWrapper(val contact: ExternalContact)

@Composable
fun ContactRow(contactWrapper: ContactWrapper) {
    // ... 
}
```

## If you need to count the scroll, use derivedStateOf, if you need to update the ui

[See](#use-derivedstateof-to-limit-recompositions)

## Use snapshotFlow for events outside of composition. For example, to send analytics or trigger pagination

https://developer.android.com/jetpack/compose/lists#react-to-scroll-position

Don't do this:

```kotlin
val listState = rememberLazyListState()

LazyColumn(state = listState) {
    // ...
}

val showButton = listState.firstVisibleItemIndex > 0

if (showButton) {
    MyAnalyticsService.sendScrolledPastFirstItemEvent()
}
```

Do this instead:

```kotlin
val listState = rememberLazyListState()

LazyColumn(state = listState) {
    // ...
}

LaunchedEffect(listState) {
    snapshotFlow { listState.firstVisibleItemIndex }
        .map { index -> index > 0 }
        .distinctUntilChanged()
        .filter { it }
        .collect {
            MyAnalyticsService.sendScrolledPastFirstItemEvent()
        }
}
```

## Avoid using 0-pixel sized items

https://developer.android.com/jetpack/compose/lists#avoid-0-size-items

Don't do this:

```kotlin
@Composable
fun Item(imageUrl: String) {
    AsyncImage(
        model = rememberAsyncImagePainter(model = imageUrl),
        modifier = Modifier.fillMaxSize(), // Height is 0 pixels
        contentDescription = null
        // ...
    )
}
```

Do this instead:

```kotlin
@Composable
fun Item(imageUrl: String) {
    AsyncImage(
        model = rememberAsyncImagePainter(model = imageUrl),
        modifier = Modifier.size(30.dp),
        contentDescription = null
        // ...
    )
}
```

## Collects values from this StateFlow and represents its latest value via State in a lifecycle-aware manner.

https://developer.android.com/jetpack/compose/state#use-other-types-of-state-in-jetpack-compose

Don't do this:

```kotlin
@Composable
fun MyScreen(viewModel: MyViewModel) {
    val uiState by viewModel.uiState.collectAsState() // Don't do this
    // ...
}
```

Do this instead:

```kotlin
@Composable
fun MyScreen(viewModel: MyViewModel) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle() // Do this
    // ...
}
```

## Retrigger remember calculations when keys change. An expansive object should create with remember

https://developer.android.com/develop/ui/compose/state#retrigger-remember

Don't do this:

```kotlin
@Composable
private fun BackgroundBanner(
    @DrawableRes avatarRes: Int,
    modifier: Modifier = Modifier,
    res: Resources = LocalContext.current.resources
) {
    val brush = ShaderBrush(
        BitmapShader(
            ImageBitmap.imageResource(res, avatarRes).asAndroidBitmap(),
            Shader.TileMode.REPEAT,
            Shader.TileMode.REPEAT
        )
    )

    Box(
        modifier = modifier.background(brush)
    ) {
        /* ... */
    }
}
```

Do this instead:

```kotlin
@Composable
private fun BackgroundBanner(
    @DrawableRes avatarRes: Int,
    modifier: Modifier = Modifier,
    res: Resources = LocalContext.current.resources
) {
    val brush = remember(key1 = avatarRes) {
        ShaderBrush(
            BitmapShader(
                ImageBitmap.imageResource(res, avatarRes).asAndroidBitmap(),
                Shader.TileMode.REPEAT,
                Shader.TileMode.REPEAT
            )
        )
    }

    Box(
        modifier = modifier.background(brush)
    ) {
        /* ... */
    }
}
```

## Retrigger remember calculations when keys change. Minimize the number of keys.

https://developer.android.com/develop/ui/compose/state#retrigger-remember

Don't do this:

```kotlin
@Composable
private fun BackgroundBanner(
    item: BackgroundItem,
    modifier: Modifier = Modifier,
    res: Resources = LocalContext.current.resources
) {
    val brush = remember(key1 = item) {
        ShaderBrush(
            BitmapShader(
                ImageBitmap.imageResource(res, item.avatarRes).asAndroidBitmap(),
                Shader.TileMode.REPEAT,
                Shader.TileMode.REPEAT
            )
        )
    }

    Box(
        modifier = modifier.background(brush)
    ) {
        /* ... */
    }
}
```

Do this instead:

```kotlin
@Composable
private fun BackgroundBanner(
    @DrawableRes avatarRes: Int,
    modifier: Modifier = Modifier,
    res: Resources = LocalContext.current.resources
) {
    val brush = remember(key1 = avatarRes) {
        ShaderBrush(
            BitmapShader(
                ImageBitmap.imageResource(res, avatarRes).asAndroidBitmap(),
                Shader.TileMode.REPEAT,
                Shader.TileMode.REPEAT
            )
        )
    }

    Box(
        modifier = modifier.background(brush)
    ) {
        /* ... */
    }
}
```

## Use single state and udf

https://developer.android.com/jetpack/compose/state#state-hoisting

Don't do this:

```kotlin
@Composable
fun MyScreen(
    // ...
) {
    val state by viewModel.isLoading.collectAsStateWithLifecycle()
    val isError by viewModel.isError.collectAsStateWithLifecycle()
    val data by viewModel.data.collectAsStateWithLifecycle()

    // ...
}
```

Do this instead:

```kotlin
data class ScreenUiState(
    val isLoading: Boolean,
    val isError: Boolean,
    val data: List<Item>,
)

@Composable
fun MyScreen(
    // ...
) {
    val state by viewModel.model.collectAsStateWithLifecycle()

    // ...
}
```

## Don't use viewModel in nested composables

https://developer.android.com/jetpack/compose/state-hoisting#screen-ui-state,
https://developer.android.com/jetpack/compose/state-hoisting#property_drilling

Don't do this:

```kotlin
@Composable
fun ParentScreen(
    viewModel: MyViewModel = viewModel()
) {
    // ...
    ChildContent(state, viewModel) // Don't do this
}

@Composable
fun ChildContent(
    viewModel: MyViewModel // Don't do this
) {
    // ...
    viewModel.onEvent(MyEvent.SomeEvent) // Don't do this
}
```

Do this instead:

```kotlin
@Composable
fun ParentScreen(
    viewModel: MyViewModel = viewModel()
) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    // ...
    ChildContent(state, onEvent = viewModel::onEvent) // Do this
}

@Composable
fun ChildContent(
    state: MyState,
    onEvent: (MyEvent) -> Unit // Do this
) {
    // ...
    onEvent(MyEvent.SomeEvent) // Do this
}
```

## Don't use Main Thread for calculations

Do not overload the Main Thread; as much as possible, everything that goes to the ViewModel should be executed on
another thread

## Use StateFlow and asStateFlow for state in ViewModel

Don't do this:

```kotlin
// BAD
class MyViewModel : ViewModel() {
    val uiState = MutableStateFlow(MyState())
    // ...
}
```

Do this instead:

```kotlin
// GOOD
class MyViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(MyState())
    val uiState: StateFlow<MyState> = _uiState.asStateFlow()
    // ...
}
```

## Save lambdas in remember if you don't use strong-skipping mode

Don't do this:

```kotlin
@Composable
fun MyButton(onClick: () -> Unit) {
    Button(onClick = onClick) {
        Text("Click me")
    }
}

// В родителе:
MyButton(onClick = { /* обработка */ }) // Лямбда создаётся при каждом рендере
```

Do this instead:

```kotlin
@Composable
fun MyButton(onClick: () -> Unit) {
    Button(onClick = onClick) {
        Text("Click me")
    }
}

// В родителе:
val onClickRemembered = remember { { /* обработка */ } }
MyButton(onClick = onClickRemembered) // Лямбда неизменяемая, нет лишней рекомпозиции
```

## Use stable types for parameters in Composable functions

https://developer.android.com/develop/ui/compose/lifecycle#skipping

Don't do this:

```kotlin
// The function has a non-Unit return type
@Composable
fun Greeting(name: String): String {
    Text(text = "Hello $name!")
    return "Greeted $name"
}

// A required parameter is of a non-stable type
data class User(var name: String) // Mutable property makes this type non-stable

@Composable
fun UserProfile(user: User) { // User is a non-stable type
    Text(text = "User: ${user.name}")
}
```

Do this instead:

```kotlin
// The function has a Unit return type
@Composable
fun Greeting(name: String) {
    Text(text = "Hello $name!")
}

// A required parameter is of a stable type
data class User(val name: String) // Immutable properties make this type stable

@Composable
fun UserProfile(user: User) { // User is a stable type
    Text(text = "User: ${user.name}")
}
```

## Minimize the number of parameters in Composable functions

https://developer.android.com/develop/ui/compose/architecture#composable-parameters

Don't do this:

```kotlin
@Composable
fun Header(news: News) {
    // Recomposes when a new instance of News is passed in.
}
```

Do this instead:

```kotlin
@Composable
fun Header(title: String, subtitle: String) {
    // Recomposes when title or subtitle have changed.
}
```

## Use staticCompositionLocalOf if the value is highly unlikely to change or will never change

https://developer.android.com/develop/ui/compose/compositionlocal#creating-apis

Don't do this:

```kotlin
val LocalConfig = compositionLocalOf<Config> {
    // ...
}
```

Do this instead:

```kotlin
val LocalUser = staticCompositionLocalOf<Config> {
    // ...
}
```

## Use alternatives to CompositionLocal if possible

https://developer.android.com/develop/ui/compose/compositionlocal#explicit-params

Don't do this:

```kotlin
@Composable
fun MyComposable(myViewModel: MyViewModel = viewModel()) {
// ...
    MyDescendant(myViewModel.data)
}

// Don't pass the whole object! Just what the descendant needs.
// Also, don't  pass the ViewModel as an implicit dependency using
// a CompositionLocal.
@Composable
fun MyDescendant(myViewModel: MyViewModel) { /* ... */
}
```

Do this instead:

```kotlin
// Pass only what the descendant needs
@Composable
fun MyDescendant(data: DataToDisplay) {
// Display data
}
```

## Constraint Layout in Compose don't give advantages as in View XML

https://developer.android.com/jetpack/compose/layouts/constraintlayout

# List Optimization

## Use lazy layout keys

* https://developer.android.com/jetpack/compose/performance/bestpractices#use-lazylist-keys

Don't do this:

```kotlin
@Composable
fun NotesList(notes: List<Note>) {
    LazyColumn {
        items(
            items = notes
        ) { note ->
            NoteRow(note)
        }
    }
}
```

Do this instead:

```kotlin
@Composable
fun NotesList(notes: List<Note>) {
    LazyColumn {
        items(
            items = notes,
            key = { note ->
// Return a stable, unique key for the note
                note.id
            }
        ) { note ->
            NoteRow(note)
        }
    }
}
```

## Beware of putting multiple elements in one item

https://developer.android.com/jetpack/compose/lists#multiple-elements-one-item

Don't do this:

```kotlin
LazyVerticalGrid(
    columns = GridCells.Adaptive(100.dp)
) {
    item { Item(0) }
    item {
        Item(1)
        Item(2)
    }
    item { Item(3) }
    // ...
}
```

Do this instead:

```kotlin
LazyVerticalGrid(
    columns = GridCells.Adaptive(100.dp)
) {
    item { Item(0) }
    item {
        Item(1)
        Divider()
    }
    item { Item(2) }
    // ...
}
```

## Consider adding contentType

https://developer.android.com/jetpack/compose/lists#content-type

Don't do this:

```kotlin
LazyColumn {
    items(elements) {
        // ...
    }
}
```

Do this instead:

```kotlin
LazyColumn {
    items(elements, contentType = { it.type }) {
        // ...
    }
}
```

## Avoid nesting components scrollable in the same direction

https://developer.android.com/jetpack/compose/lists#avoid-nesting-scrollable

Don't do this:

```kotlin
// throws IllegalStateException
Column(
    modifier = Modifier.verticalScroll(state)
) {
    LazyColumn {
        // ...
    }
}
```

Do this instead:

```kotlin
LazyColumn {
    item {
        Header()
    }
    items(data) { item ->
        PhotoItem(item)
    }
    item {
        Footer()
    }
}
```

# Modifier Optimization

## Reuse Modifier

https://developer.android.com/jetpack/compose/modifiers#reusing-modifiers

Don't do this:

```kotlin
@Composable
fun MyItem() {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp)
            .background(Color.Gray)
    ) {
        Text("Item 1")
        Text("Item 2")
    }
}
```

Do this instead:

```kotlin
val itemModifier = Modifier
    .fillMaxWidth()
    .padding(16.dp)
    .background(Color.Gray)

@Composable
fun MyItem() {
    Column(modifier = itemModifier) {
        Text("Item 1")
        Text("Item 2")
    }
}
```

## Extracting and reusing modifiers when observing frequently changing state

https://developer.android.com/develop/ui/compose/modifiers#extracting_and_reusing_modifiers_when_observing_frequently_changing_state

Don't do this:

```kotlin
@Composable
fun LoadingWheelAnimation() {
    val animatedState = animateFloatAsState(/*...*/)

    LoadingWheel(
        // Creation and allocation of this modifier will happen on every frame of the animation!
        modifier = Modifier
            .padding(12.dp)
            .background(Color.Gray),
        animatedState = animatedState
    )
}
```

Do this instead:

```kotlin
// Now, the allocation of the modifier happens here:
val reusableModifier = Modifier
    .padding(12.dp)
    .background(Color.Gray)

@Composable
fun LoadingWheelAnimation() {
    val animatedState = animateFloatAsState(/*...*/)

    LoadingWheel(
        // No allocation, as we're just reusing the same instance
        modifier = reusableModifier,
        animatedState = animatedState
    )
}
```

## Extracting and reusing unscoped modifiers. Use reusable modifiers in lazy lists and grids

https://developer.android.com/develop/ui/compose/modifiers#extracting_and_reusing_unscoped_modifiers

Don't do this:

```kotlin
@Composable
private fun AuthorList(authors: List<Author>) {
    LazyColumn {
        items(authors) {
            AsyncImage(
                // ...
                modifier = Modifier
                    .padding(bottom = 12.dp)
                    .size(216.dp)
                    .clip(CircleShape),
            )
        }
    }
}
```

Do this instead:

```kotlin
val reusableItemModifier = Modifier
    .padding(bottom = 12.dp)
    .size(216.dp)
    .clip(CircleShape)

@Composable
private fun AuthorList(authors: List<Author>) {
    LazyColumn {
        items(authors) {
            AsyncImage(
                // ...
                modifier = reusableItemModifier,
            )
        }
    }
}
```

# Image Optimization

## Use an image loading library, which scales down your image to fit the size of your view on screen

https://developer.android.com/develop/ui/compose/graphics/images/optimization#bitmap-size

Don't do this:

```kotlin
@Composable
fun ProfileImage() {
    // Loads full-resolution image into memory, even if the Composable is small
    Image(
        painter = painterResource(id = R.drawable.large_profile_picture),
        contentDescription = "Profile picture",
        modifier = Modifier
            .size(64.dp) // Small display size
            .clip(CircleShape)
    )
}
```

Do this instead:

```kotlin
import coil.compose.AsyncImage

@Composable
fun ProfileImage() {
    // Coil automatically requests an image scaled to the size of the Composable
    AsyncImage(
        model = ImageRequest.Builder(LocalContext.current)
            .data(R.drawable.large_profile_picture)
            .size(64) // Request an image close to displayed size
            .build(),
        contentDescription = "Profile picture",
        modifier = Modifier
            .size(64.dp)
            .clip(CircleShape)
    )
}
```

## Use vectors over bitmaps where possible

https://developer.android.com/develop/ui/compose/graphics/images/optimization#vectors-bitmap

Don't do this:

```kotlin
Image(
    painter = painterResource(id = R.drawable.my_bitmap),
    contentDescription = null,
    modifier = Modifier.size(24.dp)
)
```

Do this instead:

```kotlin
Image(
    painter = painterResource(id = R.drawable.my_vector),
    contentDescription = null,
    modifier = Modifier.size(24.dp)
)
```

## Supply alternative resources for different screen sizes

https://developer.android.com/develop/ui/compose/graphics/images/optimization#screen-sizes

Don't do this:

```text
res/
 └── drawable/
      └── logo.png   // 2000x2000 px, always loaded regardless of screen density
```

```kotlin
@Composable
fun AppLogo() {
    // Always loads the same huge bitmap, even on low-density screens
    Image(
        painter = painterResource(R.drawable.logo),
        contentDescription = "App logo",
        modifier = Modifier.size(64.dp)
    )
}
```

Do this instead:

```text
res/
 ├── drawable-mdpi/
 │    └── logo.png   // ~48x48 px
 ├── drawable-hdpi/
 │    └── logo.png   // ~72x72 px
 ├── drawable-xhdpi/
 │    └── logo.png   // ~96x96 px
 ├── drawable-xxhdpi/
 │    └── logo.png   // ~144x144 px
 └── drawable-xxxhdpi/
      └── logo.png   // ~192x192 px
```

```kotlin
@Composable
fun AppLogo() {
    // Automatically picks the correct bitmap for the device density
    Image(
        painter = painterResource(R.drawable.logo),
        contentDescription = "App logo",
        modifier = Modifier.size(64.dp)
    )
}
```

## When using ImageBitmap, call prepareToDraw before drawing

https://developer.android.com/develop/ui/compose/graphics/images/optimization#preparetodraw

Don't do this:

```kotlin
@Composable
fun CustomImage() {
    // Decode the bitmap but do not prepare it for GPU upload
    val imageBitmap: ImageBitmap = ImageBitmap.imageResource(
        res = LocalContext.current.resources,
        id = R.drawable.landscape
    )

    Canvas(modifier = Modifier.fillMaxSize()) {
        // First draw may stutter because GPU upload happens lazily
        drawImage(imageBitmap)
    }
}
```

Do this instead:

```kotlin
@Composable
fun CustomImage() {
    // Decode the bitmap
    val imageBitmap: ImageBitmap = ImageBitmap.imageResource(
        res = LocalContext.current.resources,
        id = R.drawable.landscape
    )

    // Hint GPU to prepare texture ahead of time
    LaunchedEffect(imageBitmap) {
        imageBitmap.prepareToDraw()
    }

    Canvas(modifier = Modifier.fillMaxSize()) {
        // Smooth rendering because texture is already uploaded
        drawImage(imageBitmap)
    }
}
```

## Prefer passing a Int DrawableRes or URL as parameters into your composable instead of Painter

https://developer.android.com/develop/ui/compose/graphics/images/optimization#pass-url

Don't do this:

```kotlin
// Over this:
@Composable
fun MyImage(painter: Painter) {
    // ...
}
```

Do this instead:

```kotlin
// Prefer this:
@Composable
fun MyImage(url: String) {

}
```

## Don’t store a bitmap in memory longer than you need it

https://developer.android.com/develop/ui/compose/graphics/images/optimization#bitmap-storage

Don't do this:

```kotlin
@Composable
fun BadImageList() {
    // Loads ALL images into memory eagerly
    val images = listOf(
        ImageBitmap.imageResource(id = R.drawable.photo1),
        ImageBitmap.imageResource(id = R.drawable.photo2),
        ImageBitmap.imageResource(id = R.drawable.photo3),
        // … potentially hundreds more
    )

    Column {
        images.forEach { bitmap ->
            Image(
                bitmap = bitmap,
                contentDescription = null,
                modifier = Modifier
                    .fillMaxWidth()
                    .height(200.dp)
            )
        }
    }
}
```

Do this instead:

```kotlin
@Composable
fun GoodImageList() {
    val imageIds = listOf(
        R.drawable.photo1,
        R.drawable.photo2,
        R.drawable.photo3,
        // … potentially hundreds more
    )

    LazyColumn {
        items(imageIds) { resId ->
            Image(
                painter = painterResource(id = resId),
                contentDescription = null,
                modifier = Modifier
                    .fillMaxWidth()
                    .height(200.dp)
            )
        }
    }
}
```

## Don’t package large images with your AAB/APK file

https://developer.android.com/develop/ui/compose/graphics/images/optimization#image-packaging

Don't do this:

```text
app/
 └── src/main/res/drawable/
      └── large_background.png  // 5000x5000 px
      └── high_res_icon.png     // 4000x4000 px
```

```kotlin
@Composable
fun BadImageScreen() {
    // Loads large images directly from APK
    Column {
        Image(
            painter = painterResource(R.drawable.large_background),
            contentDescription = null,
            modifier = Modifier.fillMaxSize()
        )
        Image(
            painter = painterResource(R.drawable.high_res_icon),
            contentDescription = null,
            modifier = Modifier.size(200.dp)
        )
    }
}
```

Do this instead:

```kotlin
import coil.compose.AsyncImage

@Composable
fun GoodImageScreen() {
    val imageUrls = listOf(
        "https://example.com/background_small.png",
        "https://example.com/icon_small.png"
    )

    LazyColumn(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        items(imageUrls) { url ->
            AsyncImage(
                model = url,
                contentDescription = null,
                modifier = Modifier
                    .fillMaxWidth()
                    .height(200.dp)
            )
        }
    }
}
```

# License

Copyright 2025 Roman Likhachev

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
