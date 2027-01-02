
* **Jeptpack Glance**: Used to build widgets, they have canonical glance layouts, they use remote views and is used to create app widgets that can be added in the user's
  home screen

* **PathHitTester**: [this](https://www.romainguy.dev/posts/2025/arbitrary-shape-tap-detection/) article explains it

* [SwipeToDismissBox](https://developer.android.com/develop/ui/compose/touch-input/user-interactions/swipe-to-dismiss): Allows you to swipe to dismiss or update an item by
swiping it to the left or right. In [this advanced animations](https://developer.android.com/develop/ui/compose/animation/advanced) examples we see how to implement, a
swipe to dismiss functionality using animations

* `NavigationSuiteScaffold` vs `SceneDecoratorStrategy`: Both APIs helps us achieve adaptive layouts, the former seems to only be available in Android and not CMP and is part of the
`androidx.compose.material3.adaptive.navigationsuite` package, so it is not exactly part of a navigation library on itself however it integrates well with any navigation library,
the latter is available in CMP and is part of the `androidx.navigation3.scene.SceneDecoratorStrategy`, as you can see is part of navigation's 3 Scene API, the scene API seems to
be more flexible however a little bit more difficult to configure, what we need to understand is what these two APIs helps us to achieve in adaptive layout, and that is displaying
the right navigation UI, which could be a navigation bar(bottom), a navigation rail, or a persistent/expanded navigation drawer, in material 3, that last one is not recommended
anymore, instead you should use an expanded navigation rail. The former API basically "automates" this process, however the former seems to be more "flexible" and can be implemented
across all CMP targets.

* **Navigation State** vs **Navigation Back Stack**: Basically the former is just an "abstract" concept and the latter is an actual component of the navigation3 API, so the state is
represented by what the content of the back stack is, the back stack is a list of `NavKey`s(objects implementing `NavKey` interface), so we need to keep a reference to this list in
order to make the `NavDisplay` "naFvigate" around `NavEntry`s by modifying the stack, a `NavEntry` is created with the `entryProvider` DSL but it can be decorated as mentioned in
**Important Navigation3 NavEntry Decorators**, which at the same time bundles the backstack inside the object returned by the function `rememberDecoratedNavEntries` which is in charge
 of somehow absorbing the backstack, decorate the `NavEntries`(provided by the `entryProvider` dsl to the param with the same name) and bundle them with the stack(provided by the
`backStack` param), it will also take a list of `NavEntry` decorators, and finally return a list of `NavEntry`s, the backstack somehow is implicitly available to the `NavDisplay`
after we call this function(We will have to look into the source code to know how but it is probably using a `CompositionLocalProvider`) which kind of obscures the backstack being
passed explicitly to `NavDisplay` to the developer so you have to keep a reference to it somewhere else so you can modify it, remember `NavEntry`s map `NavKey`s to specific
composables/screens, in this setup we just pass a list of decorated `NavEntries` and a `onBack` parameter to `NavDisplay` and we can start modifying the stack to navigate across
`NavEntry`s, what is important to know about the returned `NavEntry` list is that it only survives recompositions and config changes but not system-initiated process death, we will talk
more about this detail because if we don't survive the stack state we could loose navigation state/app state across system-initiated process death and app recreation after process death,
The other way to configure a `NavDisplay` is to pass a the backstack directly, the `onBack` lambda, and the entry in the form of `entryProvider` DSL. But we will focus in the `navDispaly`
signature that takes the `EntryList` because the functionallity added to the entries by the decorators are essential in a modern apps. So now we are talking about two lists, first the
backstack and then the nav entriest list, they are essentially list, and therefore anyway of creating a list will work, each with its own implications, using `listOf<NavEntry>()` and
`mutableListOf<NavEntry>()` are definitely valid however you would need to store it in a way that whenever you need to add, remove, move items within the list, you need to create a new
list, the initial list would be turned into a state using a funciton like `mutableState`, this way whenever we assign the new list holding the updated value of the stack it can trigger
recompositions, but also wrapp it around `remember` or `rememberSaveable` depending on the persistence you want it to have but also if the object being wrapped is parcelable which is
required by `rememberSaveable`, if you want to make it parcelable you may need to write its serializer manually, or you can store it in a `MainViewmodel` and put it in a state that is
changed by a new instance of the state whenever you need to change the state of the stack, another way make the stack state trackable to compose is to use `mutableStateListOf` depending
on the architecture of your app you could store it in the viewmodel or "locally" to your root composble or create an App state holder, which is what we usually preffer to do, however
there is an even better way to create a `NavKey`(stack) list, that is the `rememberNavBackStack()` function, it takes a list of `NavKey`s and seems to return a `mutableStateList` wrapped
arround `rememberSerializable` which we already talked about in this document, meaning that the list survives conf changes, recompositions and system-init process death, so now that we
have a list that is presistent a trackable to compose runtime, we now can be sure that our nav entries list produced by `rememberDecoratedNavEntries` can be recreated across system-init
process death and app recreation using the correct stack state and therefore landing to the correct screen when user returns to app. We will talk about hoisting the stack in a plain state
holder class which follows the state holder pattern which is what `rememberLazyListState()` does, basically we wrap the components that make our app state capable to survive system-init
process death around a state class which can only survive recompositions but not conf changes nor process death. Lets talk about it in **Multiple back stack** section below

* **Multiple Back Stacks**: Before we talk about multiple back stack we should know that in material 3 Navigation Drawers are discouraged and they recommend using bottom nav bars,
nav rails and expanded nav rails. Usually what you want is compose to be able to track the state changes of a list that survives recompositions, configuration changes and sys-init
proess death, this is possible by using the "old concept" of "saved state"/"saved state registry" which is provided by APIs like `rememberSaveable` and `rememberSerialisable` which we talk
about in this doucment in another section, in navigation composables we mentioned here this is possible through the APIs mentined in **Navigation State vs Navigation Back Stack**. So here
we want to talk about how to create some kind of nested navigation with multiple stacks, there is different approaches, you could do what is called  "exit through home" pattern, imagine you
have three top level routes A, B and C, your nav bar show those three nav options, each of those routes can navigate to other routes in its flows, for example A can hoe A -> A1 -> A2 and B
and C can do similar navigation, but in here the user always exits through the starting back stack. This means that Route A's entries are always in the list of entries, navigating to a top
level route that is not the starting route replaces the other entries. For example, navigating A->B->C would result in entries for A+C, B's entries are removed. Another way to handle backstack
is by actually keeping all visited routes, keeping a flattened back stack which is a combination of the individual back stacks of all the tabs, for example I go A->A1->A2->B->B1->C->C1->A2
then my stack would be (B, B1, C, C1, A, A1, A2) at this moment B would be our exit point, an example of these approaches can be found [here](https://github.com/android/nav3-recipes/tree/main/app/src/main/java/com/example/nav3recipes/multiplestacks)
for "exit through home" and [here](https://github.com/android/nav3-recipes/blob/main/app/src/main/java/com/example/nav3recipes/commonui/CommonUiActivity.kt) for the other approach. Ok so
how to do multiple backstacks?, first create a `rememberNavState()` composable, this takes two params, the start `NavKey` and the list/set of top level `NavKey`s, use the set of top level
`NavKey`s and transform it into a map that uses the top level key as the key and creates a stack for each key, each stack contains the top level `NavKey` as first element, do that with the
collecitons function `associateWith`, inside the mapper create the stack with `rememberNavBackStack`, again it should include the top level key which will be the root of the given nested stack,
these lists persist across any scenario in Android only, remember they use the `rememberSerializable` along with `mutableStateListOf` to be able to persist the list of keys, we will talk
about how it works in CMP in a second. Now we need to create a NavState class that takes three params, the start key, a top level route key, at applications start up this is the home tab, and is basically
the start key but wrapped just like the stack, using `rememberSerializable` and `mutableStateOf`, and the last param is the stack map we just created. The state class we are creating is what
the composable should return wrapped around `remember` so it can survive compositions, whenever a conf change or a sys-init process death happens we will recreate this state very easily with
the latest persisted top level route, and the state of the substacks for each top level route. But what about the acutal state holder?, the actual state holder is the class I just mentioned
we need to return which encapsulates the three objects I just mentioned, the state holder class is just responsible for exposing the mutable state that represents via a class property
that delegates to the mutable state that is received in the constructor just as a regular property,  the current top level

* **Navigation3 Scene API**: The scene API allows us to achieve adaptive UI, it allows us to create decorator(for displaying navigation UI dinamically), and strategies, for creating
canonical layouts(list-detall, feed layout, supporting pane, three-pane scaffold, find examples in androidx repo, in the [navigation3 examples](https://github.com/androidx/androidx/tree/androidx-main/compose/material3/adaptive/adaptive-navigation3/src/commonMain/kotlin/androidx/compose/material3/adaptive/navigation3)), but not only canonical layout, you can actually create
dialogs(a scene that has composable A on the background and a composable B on top as a dialog, use the nav3 built in `DialogSceneStrategy`), Horizontal pager scene(a scene that lets you
scroll horizontally through different screens like screen A, B and C, as if they where a lazy list but they are main screens that you can scroll through or even just a single page),
you can also try doing the [adaptive layout course/codelab](https://developer.android.com/courses/pathways/android-basics-compose-unit-4-pathway-3) in google Android's documentation,
you can also find very nice examples in the android git profile, in the [nav3-recipes repo](https://github.com/android/nav3-recipes/tree/main/app/src/main/java/com/example/nav3recipes),
a few very interesting samples are, app/src/main/java/com/example/nav3recipes/scenes/listdetail, app/src/main/java/com/example/nav3recipes/navscenedecorator(this may be the "most advance one"),
app/src/main/java/com/example/nav3recipes/multiplestacks, nav3-recipes/app/src/main/java/com/example/nav3recipes/commonui(this one shows how to organize stacks usign a different approach
than the last few mentioned here). This is possible through the `navDisplay`'s parameters(`sceneDecoratorStrategies` and `sceneStrategies`), be aware that the order of these strategies
matter, as the navDisplay will look into each of these strategies in the order they were added to its list to find the right decorator or scene strategy to return. During its search,
navDisplay/navation will look into each strategy and that strategy will let navigation know whether its scene made a match, it works a little different for scene decorators than for
scene stategies, for the latter it relies on the list of `navEntry`s in the current stack that it receives in the parameter of a method of the strategy, the strategy is supposed to
check entries metadata, that metadata is added to each `NavEntry` at the time it was declared, metadata seems to be a key-value map but keys must extend from `NavMetadataKey`, if the stack
contains some `navEntry`s that matches the metadata a given strategy is expecting it will usually forward the instances of the nav antries that matched the metadata to a class implementing the
`Scene` interface, the scene decides how those views are to be displayed, however if it doesn't make a match then it returns null, this way navigation can continue looking in other strategies.
This lets you display the right scene, it usually also relies on the windows size class of the current screen size. Now that we have a scene telling compose what it should display(e.g. list-detail),
it needs to look if there is a decorator that needs to be added around the chosen scene, usually a decorator relies solely on the current windows size class to choose what composable(decorator)
will render. That decorator is also a scene that all it does is add some UI around the already found scene match by the scene strategy, which means you pass the scene to the decorator scene,
using it as a constructor delegator is a nice pattern, in the overriden property `content`(this defines what a scene will render) we add the composable we want and call the wrapped scene
`content` property. This logic implies that navigation first resolve the scene using `sceneStrategies` and then checks for `sceneDecoratorStrategies`, in that order since the scene
returned by the former is decorated in the scene returned by the latter. now for CMP, the

* `rememberSerializable` vs `rememberSaveable` vs `remember`: The first two save objects to `SavedStateRegistry`, which is a low-level Jetpack component that serves as the centralized
bridge for saving and restoring UI state across system-initiated process death and configuration changes. It decouples state preservation from specific lifecycle components like Activities
or Fragments, allowing any custom component to register its own state-saving logic. However, the former uses KotlinX serialization which could be a little less performant than `rememberSaveable`
which uses Parcelable object only, this means the former can be used in CMP and Android, the middle one is available in Android only, The latter saves objects in memory only and can take any
type of object. This means all three can help us persist state across recompositions but the latter can't survive configuration changes and system initiated process death. Check
**Important Navigation3 NavEntry Decorators** as in Navigation3 you need some decorators in order to make some of this APIs work correctly

* **Important Navigation3 NavEntry Decorators**: In navigation 3 is important to know that we need to decorate the NavEntries with at least one decorator, that is
`SaveableStateHolderNavEntryDecorator`, and you obtain an instance of it with `rememberSaveableStateHolderNavEntryDecorator()` function, this decorates our naventries in a way that makes
calls to `rememberSaveable` and `rememberSerializable` work correctly, it seems to provide access to a save state provider. Similarly you almos always want to use `ViewModelStoreNavEntryDecorator`
decorator, which is obtain with the function `rememberViewModelStoreNavEntryDecorator()`, this one requires the previous mentioned decorator to be able to access a `SaveStateHandle` from
a ViewModel which is very common in android development, this decorator provides access to a `ViewModelStoreOwner` in a `CompositionLocalProvider` called `LocalViewModelStoreOwner`
which lets you instantiate viewmodels from a composable in a nav entry aka "content", which means it allows you to scope view models to a `NavEntry`, this changes the composables default behavior
which is that viewModels are scoped to the nearest `ViewModelStoreOwner` which is usually a fragment or activity by default, causing viewmodels to be retained much longer than a composable
lifecycle, it still alive even when the `NavEntry`/composable is not part of the composition, but scoping it to the `NavEntry` changes this behavior and makes sure the VM is cleared whenever
a `NavEntry` is not part of the composition anymore, a good practice would be to scope very specific viewmodels to child composables, for example a small
dialog that launches an interaction with a use case which is not launched anywhere else in the UI, might worth creating a dedicated viewmodel for it which also hold its own state,
and instead of injecting that use case to the "main" composable view model, we could only instantiate a viewmodel for as long as the dialog composable is on screen which can be done
passing a "dedicated" view model store owner, that is created in the desired composable with `rememberViewMOdelStoreOwner`. this works when retrieving viewmodels using koin as well as
just using compose's `viewModel` function. Ok so now we know what nav entry decorators do, but how to use them? well you make a list out of them and then with a `navEntryProvider` which is a
DSL to declare navigation entries, navigation entries are composed of a key and a composable, that key is used to see what is the top key in the stack and match it to the nav entry composable
to render it to the screen, the DSL and the nav entries declared in it are turned into a decorated navEntry list of entries that are decorated with all of the decorators passed in a list
of decorator to the function `rememberDecoratedNavEntries`, it takes three params, first the backstack which is a list of `NavKey`s, that list can be created with any type of list, like `lisfOf`,
`mutableListOf`, however that list wouldn't survive configuration changes if it was modified, but even if it was modified it would cause any recomposition since it is not a state object, so
to do that you'd have to wrap it around a state object and a suitable way to write to the right place, in memory or "saved state registry" depending on if you want to survive recompositions only or
survive configuration changes and system initiated process death also, however it is more easy than that, to get a list that can track only item that have changed, removed or changed its position and
trigger recompositions then just use a `mutableStateListOf`, however that doesn't survive recompositions nor configurations changes nor system initiated process death, so then you would
have to wrap it around the previously mentioned options, `remember` or `rememberSaveable`, however it is easier than that, just create a list that is stored in the correct "saved state registry"
and therefore surviving all scenarios, recompositions, conf changes, system initiated process death, using the funtion `rememberNavBackStack`, that list is what you usually want to pass to the
`rememberDecoratedNavEntries` function, the second param it takes is the list of decorators, the third is the NavKey declaration DSL called `entryProvider`, and at the end all this function does is return
a list of `NavEntry` we can pass to the `NavDisplay` so it knows how to map the current top entry key in the stack to the right composable, however there is a caveat, this returned list doesn't
survive system initiated process death, it only survives conf changes and recompositions, that is why you need make sure that the backstack is either created with `rememberNavBackStack` or is
properly hoisted in something like a viewmodel that saves its state to a "saved state registry", and this also applies to the list of decorators however this last one may not be that critical.
It is important to know that `rememberNavBackStack` used to persist the NavKeys in the stack only works for Android, and for CMP you need to use and overload that also takes a serializer of type
`SavedStateConfiguration` that allows you to handle open polymorphism across all platforms as stated [here](https://kotlinlang.org/docs/multiplatform/compose-navigation-3.html#polymorphic-serialization-for-destination-keys)
which shows how to do "Polymorphic serialization for destination keys﻿"

* ViewModel: is a component that usually encapsulates the communication of the app's UI with lower or inner layers such as domain and/or data layer, it allows us prepare data to be presented
to user, this data represent application state and ViewModel allows to persist it across configuration changes as well as through system-initated process death by using `SaveStateHandle` if
needed, it also provides a safe space to execute suspend functions that don't get interrupted on configuration changes. In compose it can act a state holder to hoist screen level Ui state, in
some cases it could also hoist a specific Ui element state and also perform some UI logic over it, this is usually the case if the UI state needs to interact with buisness logic, i.e., it
could be a chat app that should display contact sugestinons when the user types "@", so we could hoist the Ui element state in the viewmodel in the form of a `mutableState<String>`, and
perform some UI logic from the viewmodel(state owner/state holder) also, the UI logic in this case would be a function that assigns an updated value to the UI state(this would be UI logic),
everytime it changes this launches a check, if the input contains the symbol then we perform some business logic(business logic is the implementation of product requirements) and search
locally or remotely for matches, if they are found the screen level UI state is updated so the UI can render it, that is what the [documentation](https://developer.android.com/develop/ui/compose/state-hoisting#ui-element-state) states. However some [other documentaion](https://developer.android.com/topic/architecture/ui-layer/stateholders#types-state)
states: "UI logic state holder depends on information from the data or domain layers, you should pass that information to it from a business logic state holder. This is because the business
logic state holder is longer lived than the UI logic state holder since it is independent of the UI lifecycle.", again, you can see all depends on your situation, in other words if your
business logic depends on some UI state(meaning it needs to read or write to some UI state) you can hoist the UI state and UI logic in the same Business logic state holder, in most cases,
those business logic state holders(I could call them Screen UI state holders) are viewmodels, and in the same way if a UI logic state holder needs some information from the data layer then it
is just passed to it since Business logic outlives Ui logic. It seems most of developers think your screen UI state should only be one, but it seems that the NowInAndroid app shows something
different, they do combine some flows but a viewmodel could be producing more than one type of UI state, besides it might be problematic trying to emit a new single state from multiple flows
that are not related in any way(combining flows), so insted you could have different state objects and therefore different state reads in your UI, this doesn't seems to be an antipattern and
you should always chose the right tool, and not force your components into a one size fits all solution, and this extactly what is [stated here](https://developer.android.com/topic/architecture/ui-layer#additional-considerations),
only goup states into state objects that are related, you can still have multiple streams if they can be rendered independently from each other, however you can combine stream sources of
state change and one-shot APIs as sources of state changes, as you can [see here](https://developer.android.com/topic/architecture/ui-layer/state-production#one-shot-and). As you can see, there is two "types" of UI
state, Screen UI State, this on usually lives in a VM but it could be a class(state holder), and the other type is UI-element state, the screen UI state is application data transformed by the
ViewModel, or in other words, is what you need to display on the screen. And Ui-element state are the properties intrinsic to UI elements that influence how they are rendered(the visibility,
the input text, enable/disable click). There is also two types of logic, Business logic, which usually changes app data state, thefore changing screen UI state, the vm could be in charge of
applying some filters over it, or combine two different data sources, which is also business logic. These changes are triggered by user input/events aka user interactions with UI components or
external resources like a response from a server. We also have UI logic, which acts over UI state, like changing the color or size of a text based on some value or screen state. Again UI state
can be of two types, but we also said they both can live in the same state holder(if UI element state needs to interact with business logic), either way, we can say UI state is application data
transformed by the ViewModel(state holder).

* Events: In MVI events could be called Intents, and in that context events cause actions, those actions can result in state changes or side effects(navigate to another screen, show a dialog).
However in the context of compose and in the context of Android's [UI layer architecture documentation](https://developer.android.com/topic/architecture/ui-layer/events), events still reperesent user input/actions/intents, however those are UI events, and they say there can be ViewModel events, like when a user clicks to download a file, the user event is the click, it
can cause screen UI state changes, but it will download and when it is completed that can be considered a VM event, they both should cause immediate state changes, it needs to be safe
so using kotlin channels or mutableSharedFlow is wonrg because it is not their nature, we could adapt a shared flow to reply the last messagge but that would make it behave like a state flow
which is exactly why you should use a state flow instead, another option to reduce state changes and "stream" them asap is compose runtime state objects like `mutablesStateList` or `mutableState`, you can expose them with a private setter backing field

* When using a `HorizontalPager` you might like to create a custom LifecycleOwner so that only the visible, settled page is RESUMED, while setting a maxState of STARTED for the adjacent, off-screen pages as [stated here](https://developer.android.com/topic/libraries/architecture/lifecycle#create-custom-lifecycle-owner)

* In fragments and activities we have the component lifecycle and also the view lifecycle, both are represented by an interface called `LifecycleOwner`, but a component's lifecycle can
live longer than the view's lifecycle, the view's lifecycle is known as `viewLifecycleOwner`, the fragment's and activity's lifecycle starts with `onCreate` and ends with `onDestroy`,
the view's lifecycle starts with `onCreateView` and ends with `onDestroyView`, in compose we still have the fragments or activity's lifecycle but there is no view lifecycle,
either a composable is part of the compositon or not, that's its lifecycle, and in compose we can interact with it's host component lifecycle with the following side effects `LifecycleEventEffect(Lifecycle.Event.ON_RESUME)`, `LifecycleStartEffect(Key)`, `LifecycleResumeEffect(cameraController)`. You can access to the host component'a lifecycle owner with the
composition local `LocalLifecycleOwner`. and you interact with the compose equivalent of `viewLifeCycleOwner` with APIs like `LaunchedEffect`, `DisposableEffect`, `collectStateWithLifecycle`. Compose doesn't implement the `lifeCycleOwner` interface so that concept doesn't exist in compose itself, but they view that the `viewLifeCycleOwner` represents
behave similarly to the lifecycle of a composable, when the user navigates forward or backward the view is destroyed in both cases, navigatin backwards also destroy the host component,
forward navigations keeps destroys the UI but keeps the host component, when the app is sent to the background and if process is not killed by the system due to resource contraints while
in background then the component is just in stop state and the UI remains in memory, in the views UI toolkit it means the view is also in stopped state(but still in memory), in compose it
only means that the composition remains in memory, if the process is not killed by the system by the time we retunr the app to the foreground we just continue using the same instance of the
UI, in configuration changes the UI is recreated in both UI toolkits. Find [here](https://developer.android.com/topic/libraries/architecture/lifecycle#use-cases) some use cases of lifecycle
effects, like use the start effect for location collection, for video playback use resume effect, for starting and stopping network streaming you might be using a Kotlin Flow from a network socket and for that you use `collectAsStateWithLifecycle`, all this APIs will stop when the app is in the background(yo need to implement the on dispose callbacks, resume call it on pause,
start calls it on sto) but also if the composable leaves the composition  interfaceoff course. In Compose, the LifecycleOwner is implicitly available through the CompositionLocal named
`LocalLifecycleOwner`. By default, the root host of your composition hierarchy provides this owner. Navigation libraries (like Navigation 3) automatically creates a new LifecycleOwner to
scope lifecycle states to specific sections of the UI to give each individual screen its own lifecycle, they probably use `rememberLifecycleOwner()` API. State is safe: You can update
`MutableState` (for example, with `uiState.value` = ...) at any time, even when the app is in the background. Compose waits until the app is visible to render the changes.
t
* Android AGSL, `RuntimeShader`, `ShaderBrush` are only supported after Android 33, so in lower versios of Android instead of showing these, you could create a `SolidColor` instead of a
 brush. To draw shader ins previous android versions you can use Timo's Drick [compose pixel shader library](https://github.com/timo-drick/compose_libraries/tree/main/opengl_pixel_shader)

* **UI tree**, and **UI hierarchy**: Although they might be used interchangeably in other guides, they have different meanings:
  * The Composition is the record of the call graph of composable functions.
  * The UI tree or UI hierarchy is the tree of LayoutNode constructed, updated, and maintained by the composition process.
 
* **Useful Modifiers**: `paddingFromBaseline`, `selectableGroup`, `layout`(to customize an existing composable), `onSizeChanged`, `onGloballyPositioned`, `wrapContentSize` lets you align
  the composable even when it is the content of a Surface composable, `requiredSize` lets you create a child with a size bigger than what its parent composable allows, it is centered by dedault
  but I already mentioned `wrapContentSize` which can be used to change its alignment. `basicMarquee()` is applied to a modifier passed to a `Text` composable and it will animate the text
  automatically. `paddingFromBaseline(top = 50.dp)` kind of useful for texts. `matchParentSize` is only available in a BoxScope. [here](https://developer.android.com/develop/ui/compose/modifiers-list)
  is a list of all modifiers. `onVisibilityChanged` is useful in lazy lists, this allows us to know when an item is on screen. `visible` modifier lets you hide a composable without chaning
  the layout around it, i.e. the composable is still measured but isn't placed or drawn, as opposed to changing the alpha this one also removes the element from the accessibility tree and
  disables touch interactions while preserving its layout space. `layoutId` useful in custom layouts because you can call `measurable.layoutId` to identify measurables using an id. Always
  use `sharedElement` as the first modifier in the chain. `onPlaced` it can tell you the position relative to its parent, to the root, or to the window. `zIndex` very useful in a Box, it
  can control the order in the Z axis in which nodes are rendered.

* `modifierLocalOf`

* **Styling texts**: you can use `buildAnnotatedString` and use `withStyle` (pass this one a `SpanStyle` for even more interesting effects) and call `append` to pass strings with different
  colors and styles to a `Text` composable, at the same level of `append`, you can pass `withLink` which needs a `LinkAnnotation.Url` so you can create links in your text. Use
  `style = TextStyle.Default.copy(lineBreak = LineBreak.Paragraph)` param in a `Text` composable as this breaking behavior produces a more
  visually balanced result than the Simple line breaking, also consider passing `hyphens = Hyphens.Auto` to the text style so you your texts get hypened.

* [Style Rich Text Input (TexField)](https://developer.android.com/develop/ui/compose/text/rich-text-input): See how you can sytle textfields in the link in the tilte

* **Autofill**: To enable autofill you just need `semantics` modifier in the username/email and password field. With these modifiers in place when a user clicks into an Autofill-enabled field,
  if there is relevant data stored, they see a chip in the toolbar above the keyboard that prompts them to fill in credentials without you needing to add more code. Similarly when saving
  credentials entered for the first time compose automatically tries to determine when a user navigates from a page and commits the inputted credentials. Once a field is Autofill-enabled,
  it will automatically save credential information when a user navigates away from the page without requiring any additional code. However in the case you want to show a dialog to the
  user asking if they want to save their info you need to get a reference to the Autofill Manager, `val autofillManager = LocalAutofillManager.current`, and then invoke `autofillManager?.commit()`
  from whatever event you need to save the credentials from. If you want to remove credentials that the user has inputted, call `AutofillManager.cancel` to delete any pending data without
  saving it. When a text field has been populated with credentials the component changes color to signal that Autofill has successfuly completed and you can change that colo with this
  composition local `LocalAutofillHighlightColor`

  ```
   Modifier.semantics { contentType = ContentType.Username + ContentType.EmailAddress }
   Modifier.semantics { contentType = ContentType.NewPassword }
  ```

* **Fonts**: when choosing a font you might like to know its axis, google fonts info is [here](https://fonts.google.com/variablefonts#font-families).

* **Custom Modifiers(Modifiers.Node vs Modifier.Element vs ModifierNodeElement**: `ModifierNodeElement` seems to be the a class which glues the `Element` interface and `Node` abstract class,
the former(Elemeent) just represents an element in the modifier chain(`Modifier` is a linked list), and the latter seems to be the node that is added to the composition(UI tree), it represents
the `Element` and we interact with it through an instance of a `ModifierNodeElement` which is in charge of implementing the `Element` interface and instantiate the class that implements
the `Node` abstract class, after that, a modifier factory helps us instantiate the `ModifierNodeElement`, for example the `Modifier.background` modifier is the factory, it instantate a
`BackgroundElement` and pass it to the Modifier collection, that class implements `ModifierNodeElement`(this implements the `Element` interface) of `BackgroundNode` type, that is the node
and the type has to be declared in a generic parameter of `ModifierNodeElement`, that type is the type of node the element is going to instatiate. When creating custom composable modifier
factories take into account that those will run on every recomposition as stated [here](https://developer.android.com/develop/ui/compose/custom-modifiers#never-skipped), this happens because
they return a value(comosables that return a value are not restartable nor skippable), in contrast, non-composable modifier factories can be hoisted out of composable functions to allow
easier reuse and improve performance as stated [here](https://developer.android.com/develop/ui/compose/custom-modifiers#called-within-function). `ModifierNodeElement` classes are stateless
and new instances are allocated each recomposition, whereas `Modifier.Node` classes can be stateful and will survive across multiple recompositions, and can even be reused. There is different
predefined node types that you can use, they're listed [here](https://developer.android.com/develop/ui/compose/custom-modifiers#implement-modifier-node), the type of node you use will
determine the capabilities your modifier will have and your node can implement more than one type.

* Debug in layout inspector: You can create a custom modifier, you can use the interface `ModifierNodeElement` which gives you access to the method `InspectorInfo.inspectablePropertie` which
  lets you define properties that you can use to track the state of a composable through layout inspector

* [**Custom Layouts(composables)**](https://youtu.be/l6rAoph5UgI?si=YWKuJGogaQuThAqU): We see the word "layout" in different places in compose, `Layout` is the base composable of elements like
`Column`, `Row`, etc, it gives us access to the layout phase of the compose, where we are expected to measure and place its children or itself, as you can see the layout phase is compose consists
of two passes, measurement and placement, and at the same time, measurement pass needs should perform two actions, measure of its children and then decide its own size(probably you'd want to define
its own size based on its children size), and then we place children (if any), but there is different signatures of the `Layout` composable used in different scenarios, they all accept a `MassurePolicy`
which gives us access to a list of `Measurables` which basically are its children (if any, there is signature that doesn't accept children), and also gives us access to the next `layout` word ocurence,
which is a DSL that defines the size of the `Layout` composable itself and in this DSL we can place children(if any children at all), the signature that doesn't accept any content/children should be
used for truly leaf nodes, maybe we can use to draw shapes, this is the signature that `Spacer` uses under the hood. The next signature accepts one child, `Box`, `Column`, uses this signature. The last one
accepts a list of composables, this could be used in complex composables where one children or more depends on the size or position of other children, basically we could get something similar to a
constraint layout in this scenario. So I have mentiones `Layout`, the composable, and `layout` the DSL inside that composable, but there is more places, we see the word "layout", it can also be uses as
a broad abstract term to refer to a Compose UI elements, it can also refer to the layout compose phase which is one of the three phases of the compose rendering pipeline, it can also be found in the class
namw `LayoutNode`, which seems to be the only implementation of `ComposeUiNode` interface, `LayoutNode` is the object that "compose UI" library passes the compose runtime, it is not added by the layout
composable, instead it is actually teaching the runtime how to instantiate it when it needs, so that is the object is generated in the tree by the runtime and the interface compose interact with is
`ComposeUiNode`, compose UI is a client, in short, `LayoutNode` is the visual representation of an element in the UI tree(it is the result of the composition phase). We also have the `layout` modifier
which is used when creating custom layouts, it lets us change the size and position of the composable that it is applied in. So in terms of custom layouts what matter to us is the `Layout` composable,
`layout` DSL, and `layout()` modifier. there are ways we can manipulate a child size without all the boiler plate of a custom layout, we can use the `Modifier.requireWidth` modifier setting this to an
specific value which would ignore the parent's constraints applied on this child.

* Composition Locals: Use `LocalRippleConfiguration` with `RippleConfiguration` to change ripple per-component only this seems to be what I should use for buttons since I don't have access to the `click`
  modifier which is where I can pass a custom `indicator`, instead for an app-wide indicator configuration you should use `LocalIndication`, note that this lets you configure the indicator that modifiers
  like `clickable` use, so you can call this last one and pass it a `ripple()` so  all clicks have the same indicator. Or you can pass an object like this which uses the `createRippleModifierNode` API

  ```
  object ScaleIndicationNodeFactory : IndicationNodeFactory {
    override fun create(interactionSource: InteractionSource): DelegatableNode {
        return createRippleModifierNode(
            interactionSource =  MutableInteractionSource(),
            bounded = true,
            radius = 12.dp,
            color = ColorProducer { Color.Red },
            rippleAlpha = { RippleAlpha(
                draggedAlpha = 1f,
                focusedAlpha = 1f,
                hoveredAlpha = 1f,
                pressedAlpha = 1f
            )}
        )
    }

    override fun hashCode(): Int = -1

    override fun equals(other: Any?) = other === this
  }
  ```

* `staticCompositionLocalOf` vs `compositionLocalOf` vs `modifierLocalOf`: `staticCompositionLocalOf` is cheaper to read but expensive to observe when value changes as it will recompose
  all the UI that is below it, `compositionLocalOf` more expensive to read because the runtime tracks all reads but because of the same reason it can optimize changes and only recompose
  the composables that are observing it, so use the former if your values don't change too often, and the latter if your values constantly change. `modifierLocalOf` is the
  `compositionLocalOf` but in the context of modifiers. Every modifier, after the modifier providing a value with it, has access to the provided value, the value is also available to
  layout nodes that are children of the current layout node.

* Interesting APIs: `rememberGraphicsLayer()` (`record` method) lets you create a graphics layer from a composable and then you can draw it through a `ContentDrawScope` (either a `drawWithContent`
  or `DrawModifierNode` in a custom modifier)

* **Custom layouts with `SubCompositionLayout`**: This is the only UI element that does not follow the composition-layout-draw phase order, this is what lazy lists use, with this layout you can optimize
performance because lets imagine you have a huge list of items you need to render (normally you just use a lazy list) what you would want to do is measure all these items then calculate how many of them
can fit the available viewport and then only compose the ones that are visible, this is possible with `SubComposeLayout`, again, normally you would have the composition-layout(measure, place)-draw phases
but here what we have is, in the measurement pass of the layout phase, we only measure some of the children(not all) and then using the size info of the ones we already measured(placebles) determine if
we need to compose more children, this means that the measurement pass of the layout phase needs to happen before the composition phase of some children, this is called "Subcomposition", it is basically
a deferred composition, this enables lazy components to add content on demand, lazy lists are built on top of this element. `BoxWithConstraints` uses a `SubComposeLayout` under the hood, this element
grants you access to incoming constraints, since it uses a `SubComposeLayout` it is doing what we mentioned before, that is, following a different rendering pipeline phases, so it goes from
composition-layout(measure some children - use those masurements to define whether it should trigger the rendering pipeline of other children(composition phase) - placement)-Drawing, sub composition can
have performance impact so only use it when one child composition phase depends on another child's measurement but don't use it if what you have is a child measurement just depending on another child measurement.
**BE AWARE COMPOSE ONLY ALLOWS YOU TO MEASURE A CHILD ONCE** but there are cases where a parent needs to know its child measure before you can measure all of them, that is what intrinsics are for, they
 allow a parent to query its children before they're actually measured, once it gets information it can pass down its children a proper constraint, intrinsic size is the natural or ideal size that a
component requires to display its elements correctly, if you say I want the max intrinsic height then the children height with the highest height will be used, and you can imagine what the min height
will do, and similarly choosing either the highest or min width. Intrinsics don't break the single measurement rule, what they do is they do some sort of premeasure, so they bend the single measurement rule
a little. Read more about the best way to use `SubcomposeLayout` [here](https://blog.shreyaspatil.dev/inside-subcomposelayout-jetpack-composes-most-misunderstood-api/), you will also
see that using `BoxWithConstraints` uses that layout under the hood and that it is actually not that expensive to use if the content inside it doesn't recompose that often.

* **How to "dinamically" know the size of a container UI Element so its children can use it**: There is different ways to get the object that can provide us with this info(`Constraints`), lets say we want
to know the container width, if we passed the container a hardcoded value then we already know, we would just need to convert from density-independent pixels to pixels, but if you have a responsive approach
like when using `fillMaxWidth` then you don't know, in this case no matter how small or big it children are, we already know the limit is the width of the available space but how much is it? we don't know,
but the constraints object knows, so now its children can use it to define its width, we define those constraints with a the `width` modifier, as already mentioned `fillMaxWidth` defines Constraints too, we
can define a minimun and maximum width or haight with modifiers like `Modifier.WidthIn`, and there is one "weird" modiifer called `Modifier.requireWidth()` which actually ignores the `Constraints` its parrent
passes to it, returning back to the modifiers used to pass down constraints to its children, the difference between `MOdifier.width()` vs `Modifier.fillMaxWidth()` vs `Modifier.widthIn()` is, that the former
defines something similar to a `Modifier.requiredWidth()` but if the requested width is greater than the parent's constraints it will respect parent's constraints that is why I maybe should say that the
`width` modifier defines a desired width, the middle one is dynamic and is useful in responsive UIs and it will always match the parent's constraint's max width, and the latter is also dynamic but requires
the container to be at least some size and it can grow dynamically as much as needed but no more than the max value defined, so now we know the object but how do we get it? we can get it in a custom layout,
inside the `MeassurePolicy` parameter, this is a functional interface which means we can override it by just using a lambda, that lambada passes to us the children that them layout has which we should measure
using the constraints and them and then place them as we want inside the layout that is acting as parent/container, and the second parameter is the one we have been talking about, it returns to us all the info
we have been talking about. There is one composable that also returns this object to us without having to implement a custom layout, it is `BoxWithConstraints`, the `layout` modifier also gives us access to it.

* **Phase State Reads:** Each phase in compose can read state, if the state that a phase reads has not chagned then the phase can be skipped

* **Navigation Elements:** I refer to the Navigation Drawer and Navigation Rail, first we should know that material 3 now recommends using rails instead of drawers. Drawers in compose material 3 should be
the outermost node(root) of a screen in order the screen to look "normal", in a regular set up this means that the drawer composable matches the viewport size (screen size), and it wraps something like
a scaffold or a navigation element like `NavDisplay` if using Nav3, There is three types of drawers: modal, dismissible, and permanent. The difference between each other is that modal and dismissible
drawers are only temporarily shown while permanent is always shown and shares the screen size with the content and therefore is more suitable for large screens. The difference between modal and dismissible
is that the former draws a scrim over the screen content and blocks any interaction with it while the latter doesn't do that so you can clearly see the content below it and interact with it. The way they're
implemented is using two components, a wrapper and the drawer content wrappers, the wrappers are these three: `ModalNavigationDrawer`, `DismissibleNavigationDrawer`, `PermanentNavigationDrawer`. The content
shouldn't be a column, row, or similar, they should be the corresponding content wrapper (AKA drawer sheet) `ModalDrawerSheet`, `DismissibleDrawerSheet`, `PermanentDrawerSheet` this is because these
content wrappers apply the material3 theme correctly, regularly you will fill these content wrappers with sections made of columns or whatever container you need but each section consists of a title,
a divider and N number of `NavigationDrawerItem`.  However, material 3 actually advices us to replace modal and dismissible navigation drawers with a baseline `NavigationRail` composable, this navigation drawer only
has a collapsed state and is persistent, so compared to the modal and dismissible nav drawers it is permanent while these drawers are only drawn on screen on demand, its size is smaller, even though it
didn't have a notion of a collapsed or expanded state the rail is collapsed and the drawers are expanded. Compared to the permanent nav drawer it is similar in the sense that the base line rail is also
permanent but is different in the sense that it size is smaller, again, the drawer is expanded and the rail is collapsed, that is why in previous versions of material 3 android guide we were advised to
combine rails and drawers as explained [here](https://developer.android.com/develop/ui/compose/designsystems/material3#navigation-components), we could still do that if we can come up with a creative
design, but again it may not be what material 3 recommends but our creativity is the limit. Material 3 has received updates and now they advise us to use a navigation rail that has expaned and
collapsed states, and they also tells us that the rail can have a modal and non-modal configurations and with these changes we most likely won't need to use nav drawers any more. To comply
with this new guidelines we have been introduced `WideNavigationRail` and `ModalWideNavigationRail`, they have some similarities with drawers, the former is permanent so is similar to
the permanent nav drawer, however is different from all drawers because it can have a collapsed state, in medium screens this would be the best state for your navigation UI, in large screens
you may use the expanded state. The latter, modal nav rail, is similar to modal and dismissible nav drawers in the sense that it is displayed temporarily and the user most likely is the one
choosing if it is shown or hidden, however it shares more similarities with modal drawer because it draws a dim/scrim above the content behind the drawer while blocking interactions as well,
but the difference, again, relies on the fact that it can be in a expanded or collapsed state. Basically the configuration that we have lost with rails is the fact that in the modal
configuration we can't interact with the content behind which is something the dismissible drawer enables us to do, but we have gained the ability to display the rail in a expanded or
collapsed state. When using drawers we usually show them when users scroll on one of the horizontal edges of the screen, but we may also had a top app bar with an action that brought
the drawer to the screen, in small screens we usually don't have both a drawer or rail, a top bar and a component I have not talked about yet, a Navigation bar, which is usually displayed
at the bottom, usually we use a scaffold to add a navigation bar and/or a top app bar, so we usually don't have these three at the same time, top app bar, navigation bar and a drawer/rail
however since the limit is our creativity, if we come up with a creative dessing we may have all these three displayed in the screen at same time at some point, for example LinkedIn has
some sort of top bar, it is actually a search bar but its location is on top so it is similar, it has a navigation bar, and it can show you a permanent drawer/expanded wide nav rail if you
do a scroll on the left edge, it actually draws a dim and block interactions with the main content which is also scrolled to the right by the same amount of the drawer width. This is how
they display their UI in a small form factor. Other way to change the navigation UI on different form factors is to show a `NavigationBar` or `BottomAppBar` in small screens, `WideNavigationRail` in collapsed mode in medium screens and a `WideNavigationRail` in expanded mode in large screens. I talk a little more on the navigation UI common in small form factors

* **Navigation UI in Small Form Factors `TopAppBar`, `TopSearchBar`, `NavigationBar`, `BottomAppBar`:** Regular cellphones are considered small form factors, I will only talk about the bars
at the top and the bottom. The bars at the top, the bar at the top are often referred to as top bar or top app bar or toolbat, they refer to the concept of a bar at the top of the screen however in
practice we can find them with specific names. The view system gave us the first implementation `ActionBar` this is bar is controlled by the system and nowadays you usually don't want to
use it due to compatibility issues and dificulty to customize its behaviour, that is why the material implementation in the view system gave us the `Toolbar` or its material
implementation `MaterialToolbar`, it is usually wrapped inside a `CollapsingToolbarLayout`(optional, is a material impl) and then a `AppBarLayout`(also optional it can be any container,
, is a material impl) which is then wrapped by `CoordinatorLayout` which also wraps another scrollable view and makes posible to get animations on the top bar. So we have seen a term,
top bar, two implementations, `ActionBar` and `Toolbar`. In compose what we want is, first, also hide the `ActionBar` and then use the material implementation `TopAppBar`, it is usually
used inside a Scaffold, we can turn this same composable into a collapsing toolbar by using nested scrolling, we just need to inform the parent container that we expect some nested
scrolling with `nestedScroll` modifier, then we need to add some scrollable content and specify a `ScrollBehavior` to the top bar and parent will do the job of expanding and collapsing our
tool bar. Material3 has much more than these 3 implementations, we have a `TopSearchBar` provided by the material3 compose implementation, however that is deprecated in favor of
`AppBarWithSearch` which seems to be a top bar with some search UI, The small `TopAppBar` also has some alternatives besides the search bar, `CenterAlignedTopAppBar` which only difference
seems to be that, it centers the title, we also have other variations, `MediumTopAppBar` and `LargeTopAppBar` which were introduced in an early
version of material3 guidelines but they are replacing both by an top bar they refer to as flexible medium and large bars(`LargeFlexibleTopAppBar`, `MediumFlexibleTopAppBar`), it seems like
these three replacements(`AppBarWithSearch`, `LargeFlexibleTopAppBar`, `MediumFlexibleTopAppBar`) in Android where introduced in some version of its 1.5.0 compose material3 implementation
which is currently in alpha, and latest version as of now is `1.5.0-alpha29`. current stable version is `1.4.0` and some of the updated material3 guidelines have not yet arrived in the
stable version and are only available in version `1.5.0`, note that compose BOM uses stable version. If the product has many actions, place those in a toolbar instead of showing the as
actions in the top bar. Avoid placing an overflow menu in the app bar when possible. A logo in the left edge of a top bar can be purely cosmetic, or can trigger an action like returning to
the home screen or refreshing it but Avoid using a it to open an expanded navigation rail. Use filled icons for clear, visible actions or use Outlined icons when using toggle buttons. The
search container of the search app bar should fill 100% of the space between leading and trailing app bar elements until it reaches 312dp. Then, it should only grow further to fill 50% of
that space. If the app bar is permament (is not collapsible) it should initially be the same color as the background, then fill with a contrasting color on scroll to provide visual
separation from the background. Search Bars are important So I will talk about them more in depth in another section.

* **Search UI:** It consist of two things, first the search bar(some sort of app bar/top bar that has a search input field), and second, the search view (a container/list) that displays
suggestions or search results and appears on the screen when the user clicks on the first component(search input), these two components are now collectively named search. Before we go
further you should know that we have to deal with large and small, medium and large screen sizes, that is why Material3 suggest two different ways to layout them, "full-screen" and
"docked", the guidelines indicate that the former is preferred in small screen setups while the latter is preffered in large screens, but there is also two styles which don't depend on the
form factor or screen size, is just a matter of style/design, we have "divided" and "contained", you should be able to use either or style in either or layout configuration, however be
aware that the "contained" style is the material expressive choice as it defines some animations and a more stylistic look, so we have two axis, layout and style. Note that the layout
configuration and style pretty much applies only to the second component, search view, the layout and style basically define how the suggestions and result are displayed on screen,
the "full-sceen" layout is similar to navigating to another screen where you only see the search, while the "docked" draws a scrim/dim on top of the screen and some sort of drop down
that is docked to the search input field, this means you can still see part of the screen. In material3 current latest stable version 1.4.0 we were given `SearchBar` and `TopSearchBar`,
these two are not truly a top app bar since they act like if an input field is draw at the top edge of the screen but there is no surface around the text field, the surrounding area
is always transparent and we can't change that, the former(`SearchBar`) is the baseline, the latter builds on top of it but adds the ability to define `ScrollBehavior` which as mentioned
before, enables us to make the search bar collapsible. These two implementations of the bar should be used in conjunction with any of the implementations of the search view, such as
`ExpandedFullScreenSearchBar` or `ExpandedDockedSearchBar` and they both implement the "divided" style. The same version of material3 in compose also gave us `DockedSearchBar` which is
an implementation that seems to unify a search bar and a docked layout search view using the divided style all in a single composable intended to be used in large screen setups.
So initially material3 only gave us the divided style but in later updates of material3(material expressive) we were introduced the "contained" style, in android that means we need to
use the 1.5.0 version of compose material3 library which starts introducing some of the updates in material expressive, as of `1.5.0-alpha29` the implementations of "contained" style
is `ExpandedFullScreenContainedSearchBar` for full-screen layouts and `ExpandedDockedSearchBarWithGap` for docked layouts (useful in medium and large screens). A change we see in this
new version is that `DockedSearchBar` was deprecated and they tell us to combine a `SearchBar` with `SearchBarState`, and `ExpandedDockedSearchBar`, so we don't have that unified
component anymore, another deprecated implementation is `TopSearchBar` which, again, is used to add collapsible capabilites to the search bar, and now instead we should use
`AppBarWithSearch` which seems to be doing pretty much the same as the previous ipmlementation but it adds `contentPadding` and `actions` parameters, since we still are in the
alpha version, these APIs may change but this is the current state. So to sum up, any of the search bars implementation can be used in any size screen, on the other hand material3
recommends the docked layout search view in medium and large screens and the expanded search view in small screens the style you choose is up to you but the "contained" style
implements material expressive. THe available implementations of search bar in version 1.4.0 is `SearchBar` and `TopSearchBar`, and in version 1.5.0 is `SearchBar` and
`AppBarWithSearch`. For the expanded layout we have `ExpandedFullScreenSearchBar` (divided style) and `ExpandedFullScreenContainedSearchBar` (contained style). For the docked layout
we have `ExpandedDockedSearchBar` (divided style) and `ExpandedDockedSearchBarWithGap`, the stable version provides only the divided style layouts and in the new version we have
both styles.

BottomAppBar() { 

FlexibleBottomAppBar() { }
HorizontalFloatingToolbar() { }
VerticalFloatingToolbar() { }

Scaffold() { }

NavigationBar() { }

* **SelectionContainer:** Wrapping `Text` composables around it lets you enable text selection, use this modifier in the composable that is out of the container `pointerHoverIcon(PointerIcon.Crosshair)`
  so the selectin icon changes, you can set it directly on a text field so other text has some selection icon and other text has other icon  `.pointerHoverIcon(PointerIcon.Hand, true)`, `TextFields` allows
  text selection out of the box. Check more info on how to copy and paste different types of data with ClipboardManager [here](https://developer.android.com/develop/ui/views/touch-and-input/copy-paste),
  when using `ClipboardManager` check [here](https://developer.android.com/privacy-and-security/risks/secure-clipboard-handling) how to use it securely

* **Graphics Layer Interesting Capabilities:** Be able to control how the content of a composable, that is using its draw layer, is composited with other content already drawn on
screen is possible using [Compositing Strategy](https://developer.android.com/develop/ui/compose/graphics/draw/modifiers#compositing-strategy)s.

* **Ways of Creating Shapes**: There is a class `RoundedCornerShape`, that inherits from `CornerBasedShape` that implements `Shape` class, all three of these are part of compose
  libraries, it can be instantiated with its constructor or a function by the same name that instantiates it for you, this shape can be used to create a circular shape.
  `RectangleShape` which inherits from `Shape` directly. We have the class `RoundedPolygon` it doesn't inherit from `Shape` and is not part of compose directly, it is actually part
  Androidx graphics package, there is convenience functions that can help you instantiate it because it can be a little complex to instantiate, those functions are `RoundedPolygon.pillStar`,
  this could look like rounded corner rectangle shape surrounded by triangles which can be softened so it could look like a punches in a comic, `RoundedPolygon.pill` is practically a
  rectangle with a pill shape which means the corners can not only be rounded but it can truly have a pill shape, `RoundedPolygon.star` is literaly a star shape but since it can be rounded
  it could look like a flower or like a lid/cap/cover (tapita, capa, chapa) of a glass coca-cola bottle, and `RoundedPolygon` for drawing hexagonx, pentagons, etc. You could instantiate it
  directly. Note that you can not use these Androidx's `RoundedPolygon` as compose shapes directly, so you can not simply pass it to the `clip` modifier, there is different ways to
  draw these `RoundedPolygon`s in compose, but basically we always turn it into an Androidx's `Path` object and then to a Compose's `Path`, we can render that path directly in the
  draw phase through a draw scope with the `drawPath` function, however a caveat of going this route is that you'd have had to known the exact position in pixls of the vertices you want
  to render, meaning you have to be precise and explicit, and define the x,y location of vertices in order to create the shape. However, ideally you should use values between 0 and 1 to
  define vertices position which would represent the percent of the size available, and if you want to use 0-1 value like I mentiond you have to scale the path when drawing it, first firgue
  out the scale you neeed, usually just dividing the size of the screen between the size of the item, and you should also know that there is different ways to scale a path you can use a `Matrix`
  set the scale to the matrix and then call `transform` on the path and pass the matrix. You can also do that by wrapping the draw path action with a  `withTransform()` function. I could use
  that the path to clip the composable to the shape of the path directly in the draw phase, for that we need `Modifier.drawWithContent`, then we create a graphics layer using
  `obtainGraphicsLayer` and configure that layer, set `setOutline` this is where the path is used since it needs a path to create the outline it need `Outline.Generic(path)`, set clip to true
  and now we can draw the content in this layer by calling `record` on the iayer object and draw the content, and finally just draw the layer. The next option is to turn the `Androidx` path object
  into a compose's `Shape` object, we just need to create a custom `Shape` class, the constructor should either receive the `RoundedPolygon` object or the dimensions or params that we can use
  to create the polygon somehow (using the convenience functions or the class constructor), with that in place we can get the Path from the polygon, turn it into a compose path and then wrapping
  Path object with` Outline.Generic(polygonPath)`, however here we have the same issue with the size which I mentioned previously, I.E. you need either handle the percentage somehow (usually with
  values between 0 - 1 to control sizing/dimensionts and postioning) or you need to know the exact position in pixels you will use on each point, easing, and inner easing if applicavle.

* **Morph Shapes In Compose:** [Here](https://developer.android.com/develop/ui/compose/graphics/draw/shapes#morph-shapes) we can see compose graphics APIs allows us to morph between
shapes on the graphics layer(draw pass). [Here](https://developer.android.com/develop/ui/compose/graphics/draw/shapes#morph-button) we have an example animationg on click, with this
we can achieve Material3 Expressive. This is possible by drawing `Morph(Polygon, Polygon)` objects.

* **Shader Brush:**  There is different shader brushes in compose, one interesting capability is using an [image as a brush](https://developer.android.com/develop/ui/compose/graphics/draw/brush#image-as-brush),
you just need to initialize it like `ShaderBrush(ImageShader(ImageBitmap.imageResource(id = R.drawable.dog)))`. It is possible to create a more custom shader brush using the approach
shown [here](https://developer.android.com/develop/ui/compose/graphics/draw/brush#brush-size),
you just need to create an object that extends `ShaderBrush` class.

* [Creating a Custom Painter](https://developer.android.com/develop/ui/compose/graphics/images/custompainter): A Painter object is used to represent something that can be drawn
(a replacement to the Drawable APIs defined in Android) and influence measurement and layout of the corresponding composable that is using it . A BitmapPainter takes an
ImageBitmap that can draw a Bitmap on screen. It is possible to create a custom painter, just extend the Painter class, and implement the `onDraw` method, which allows access to
the `DrawScope` to draw custom graphics. You can also override the `intrinsicSize`, which will be used to influence the Composable that it is contained in.

* `TabRow` vs `PrimaryTabRow` vs `ScrollableTabRow`: The former was the early implementation of a tab layout in compose, the latter two are the new ones, you can combine them
  with `HorizontalViewPager` for a full experience

* [Touch and Input in Compose](https://developer.android.com/develop/ui/compose/touch-input)(interactions)

* In your test methods, you can manually send pointer events using the performTouchInput method.
  ```
  composeTestRule.onNodeWithTag("MyList").performTouchInput {
    swipeUp()
    swipeDown()
    click()
  }
  ```

* You can have you app show sytembars temprarily in your app if you ever have issues with gestures in an edge to edge app
  ```
  WindowCompat.getInsetsController(
            LocalWindow.current!!,
            LocalView.current
        ).systemBarsBehavior =
            WindowInsetsControllerCompat.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE
  ```

* Focusable: An interactive component is a focus target by default. In other words, a UI element is a focus target if users can tap or click it. The clickable modifier also
  turns custom or standard UI elements into focus targets. A button focusable, a card is only focusable if you pass it a value to its click param. scrollable containers such
  as `LazyRow`, `LazyColumn`, and `LazyVerticalGrid` automatically act as focus groups. You don't need to explicitly apply the focusGroup modifier to them to set onEnter or onExit
  callbacks. If you want a focusable to be able to restore focus you need to add the `Modifier.focusRestorer()` modifier, if the composable is not a focus group by default just
  like the previously mentioned composables, then you need to add the `focusGroup` modifier.

# Adaptive Layouts
When developing adaptive layouts you usually want to know the size of the scree, the following is different ways to get that info. You need `WindowManager` library: `androidx.window:window`. 
This manager is both, a system service and a Jetpcak library. The system's manager is backed by a service called with the same name which manages windows on screen, z-order layering, window 
visibility, transitions, and display/window metrics at the system level. While the jetpack library gives app developers a consistent, backward-compatible API for foldables (hinges, postures),
multi-window/split-screen sizing, and activity embedding

```
val activity = LocalActivity.current ?: error("activity is null")
val density = LocalDensity.current

// other ways to get window size info
val configuration = LocalConfiguration.current
val localWindowInfo = LocalWindowInfo.current
Log.d("Screensize", "LocalConfiguration: H,${configuration.screenHeightDp} W, ${configuration.screenWidthDp}")
Log.d("Screensize", "LocalWindowInfo: H,${localWindowInfo.containerDpSize.height} W, ${localWindowInfo.containerDpSize.width}")

// to get WindowManager.getCurrentWindowMetrics() but it requires API >= 30
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
    val windowMetrics: WindowMetrics = activity.windowManager?.currentWindowMetrics
        ?: error("window manager is null")

    val widthDp = windowMetrics.bounds.width() / density.density
    val heightDp = windowMetrics.bounds.height() / density.density

    Log.d(
        "Screensize",
        "windowManager currentWindowMetrics WindowMetrics: H,$heightDp W, $widthDp"
    )
}

// gets apps window measurements without compatibility issues
WindowMetricsCalculator.getOrCreate()
    .computeCurrentWindowMetrics(activity).also {
        Log.d(
            "Screensize",
            "WindowMetricsCalculator computeCurrentWindowMetrics windowmetrics: H,${it.heightDp} W, ${it.widthDp}"
        )
    }

if (WindowSdkExtensions.getInstance().extensionVersion >= 9) {

    val windowInfo: WindowLayoutInfo =
        WindowInfoTracker.getOrCreate(activity).getCurrentWindowLayoutInfo(activity) // I can call windowLayoutInfo(activity) to get a flow

    // this seems to only work in foldables and when the foldable is expanded
    // as in closed foldables and regular devices the list is empty
    if (windowInfo.displayFeatures.isNotEmpty()) {
        val displayFeatures =
            windowInfo.displayFeatures.filterIsInstance<FoldingFeature>().firstOrNull()
                ?: error("FoldingFeature should not be null")

        val widthDp = displayFeatures.bounds.width() / density.density
        val heightDp = displayFeatures.bounds.height() / density.density

        Log.d(
            "Screensize",
            "WindowInfoTracker WindowLayoutInfo displayFeatures: H,$heightDp W, $widthDp"
        )
    }
}

// the previous above will run on every config change, one way we can avoid executing that
// much code in config changes is to initiate the flow in a viewmodel, it seems risky because
// we need to pass it an instance of a context, but it actually seems like that context
// ends up being used to get the application context, which is something that survives
// through the app's lifecycle, which should not then be a memory leak, and then we can
// convert this flow to a state flow that survives config changes but is stopped after
// a defined time window (stateIn to convert to state flow)
val flow: Flow<WindowLayoutInfo> = remember {
    // a flow
    val windowInfo = WindowInfoTracker.getOrCreate(activity)
    windowInfo.windowLayoutInfo(activity)
}

val scope = rememberCoroutineScope()

val infoFlow = flow.collectAsStateWithLifecycle(
    initialValue = null,
    context = scope.coroutineContext
)

// as mentioned above it only works in foldables and when the foldable is expanded
// as in closed foldables and regular devices the list is empty
val foldingFeature: FoldingFeature? =
    infoFlow.value?.displayFeatures?.filterIsInstance<FoldingFeature>()?.firstOrNull()

if (foldingFeature != null) {
    val widthDp = foldingFeature.bounds.width() / density.density

    val heightDp = foldingFeature.bounds.height() / density.density

    Log.d(
        "Screensize",
        "WindowInfoTracker windowLayoutInfo FoldingFeature flow: H,$heightDp W, $widthDp"
    )
}
```

the following is the sample log in a foldable device when it is opened, also after rotation, note that anything fetching `WindowLayoutInfo` won't show in regular devices
or foldables when closed as explained in notes bellow.
```
LocalConfiguration: H,883 W, 852
LocalWindowInfo: H,882.87177.dp W, 851.6923.dp
windowManager currentWindowMetrics WindowMetrics: H,882.87177 W, 851.6923
WindowMetricsCalculator computeCurrentWindowMetrics windowmetrics: H,882.87177 W, 851.6923
WindowInfoTracker WindowLayoutInfo displayFeatures: H,882.87177 W, 0.0
WindowInfoTracker windowLayoutInfo FoldingFeature flow: H,882.87177 W, 0.0

//after rotation

LocalConfiguration: H,852 W, 883
LocalWindowInfo: H,851.6923.dp W, 882.87177.dp
windowManager currentWindowMetrics WindowMetrics: H,851.6923 W, 882.87177
WindowMetricsCalculator computeCurrentWindowMetrics windowmetrics: H,851.6923 W, 882.87177
WindowInfoTracker WindowLayoutInfo displayFeatures: H,0.0 W, 882.87177
WindowInfoTracker windowLayoutInfo FoldingFeature flow: H,0.0 W, 882.87177
```

`LocalConfiguration` gives access to width and height directly in deep pixels (no intermediary object exits to get the info with it), `LocalWindowInfo` provides widht and height info
through a `DpSize` or `IntSize` object, so these two options don't use the `WindowMetrics` nor `WindowLayoutInfo` APIs which I talk more about later in the this paragraph. 
`WindowMetricsCalculator` gives access to a `Windowmetrics` object, `WindowInfoTracker` gives access to a `WindowLayoutInfo` object. `WindowsMetrics` are more about the size of the 
app's window while `WindowLayoutInfo` includes size info through a list of `DisplayFeature`s, however this is tricky because the list is empty when a folded device is in its clsoe state
and also in normal devices (not foldables), so you could only see its `bounds` property that actually only returns one metric as you can see in the sample log on foldables that 
are either half open or fully open, so it is not good for getting window size as the list can be empty in some scenarios. `WindowLayoutInfo` is actually meant to know more about the display,
the list of `DisplayFeature`s will include instances of `FoldingFeature`s, you just have to filter the list ot find the first instance, that object can tell you about `orientation`, `state` 
(FLAT, HALF_OPENED), `type` (HINGE if screen is separated physically by a hinge or FOLD when is a single surface) and is meant to be used for creating adaptive layouts. So for getting 
app's window size use `WindowsMetrics` objects or if working with compose it is even easier with `LocalWindowInfo.current`. To know if a device should display a table top (foldable is half 
open and in landscape/horizontal orientation), book (foldable is half open and in portrait/vertical orientation), or normal (foldable is fully expanded no matter if the orientation is 
horizontal or vertical) posture use `WindowLayoutInfo` or even easier, use `mediaQuery` as shown [here](https://developer.android.com/develop/adaptive-apps/guides/mediaquery#window-posture). 
Another option in compose is to use `collectFoldingFeaturesAsState()` provided by the compose material3 adaptive library which is another way to collect `WindowLayoutInfo`.

for compose adaptive use Jeptack's "Compose Material 3 Adaptive" library. Use `DeviceConfigurationOverride.then()` extension function for testing in compose, You can test multiple configuration 
parameters, such as font size, locale, theme, and layout size, all at the same time. Also see [here](https://developer.android.com/studio/preview/compose-screenshot-testing-with-testsuites) 
how you can do screenshot test with compose to verify the visual appereance of your app layout .

# [Debugging Errors With Stack Traces](https://developer.android.com/develop/ui/compose/tooling/stacktraces)
If you ever have an error difficult to understand in compose follow "Stack traces in Compose" documentation. This will add info to your stack traces useful for debugging.<

# [Performance](https://developer.android.com/develop/ui/compose/performance)
When Compose updates a frame, it goes through three phases: Composition (creates the UI tree by running composable funcs), Layout (measurement, placement), draw. Compose can 
intelligently skip any of those phases if they aren't needed. However, coding mistakes can make it hard for Compose to know which phases it can safely skip, in which case 
Compose runs all three phases, which can slow down your UI. So, many of the performance best practices are to help Compose skip the phases it doesn't need to do.

In general, you should aim to improve performance by moving calculations out of your composable functions whenever possible and deferring state reads for as long as possible.

Whenever a Compose State is read during any phase, Compose automatically records a dependency between that state and the corresponding phase. A backwards write occurs whenever 
a state is modified in a later phase (or in a downstream scope—meaning a composable scope executed later in order within the same composition pass) than where it was read. 
Backwards writes aren't necessarily a bad thing, and they don't always trigger crashes, but they are inefficient and can harm app performance in several ways:

* If backwards write occurs too often or in an infinite loop in can cause dropped frames (janks)
* First-frame correctness issues, this is a very common mistake we do when we read the height or width of a component and change the position of another component when we
  that dimension changes.

State changes should always flow forward through the phases. This means that you shouldn't read the size of a composable in the composition phase for example to change the
padding or spacing of a composable while updating the value in a latter phase such as in the layout phase using modifiers such as `onSizeChanged` which is a very common wrong
appoach, if you find yourself doing this then be sure what you need is a custom layout using the `Layout` composable, some people use `BoxWithConstraints` but this should be used
when you want to display different UI depending on the size of the screen (don't use it just to get size of screen). Don't write to state in `onGloballyPositioned`, 
`onSizeChanged`, `onPlaced`, `onLayoutRectChanged`, or `LayoutModifier` if that state is read in Composition. I you need window level size use `WindowWidthSizeClass`.  Use a 
single custom Layout or components like `FlowRow` or `LazyVerticalGrid` that adjust measurement and placement during Phase 2 without recomposing or altering state used in 
composition. If it is totatlly necessary then you can allow the first frame to be wrong but make sure the backward writes only happens once or very few times and not in an
infinite loop.

You can use layout inspector or composition debuger explained in [this video](https://youtu.be/Z96wfbID_Yc?si=siHG_R-8tBl0Fg8C)(18:49). Static params won't change during
the whole process life, unchanged means param is the same as in previous composition, evaluating means which a nested composable is consuming it and it will determine if
it changed or not, unstable for unstable types so it causes recompositions, and changed which means the value is different from the value in the previous recomposition.

For loading images use something like Coil and load them asynchrounously

```
// insted of
val painter: Painter = painterResource(R.drawable.big_image)
// do
val painter: Painter = rememberAsynImagePainter(R.drawable.big_image)

// if you load it from the network load your placeholder with rememberAsynImagePainter
```

When you are transitioning to a heavy-UI screen you could do something like

```
val showVideo by produceState(initialValue = false) { value = true }

if (!showVIdeo) {
 // Display a placeholder during transition if video is loading from network users won't see video anyway
 PlaceHodlerUi()
} else {
 // DIsplay video player after transition
 VideoPlayer()
}
```

## Modifiers Breakdown By Phase
In [this](https://developer.android.com/develop/ui/compose/performance/modifier-phases) documentation you can see a list of modifiers by phase, you can also use it to find
interesting modifiers. You can find the correct modifier to deffer state read into later phase.

## [Stability](https://developer.android.com/develop/ui/compose/performance/stability)
Compose considers types to be either stable or unstable. A type is stable if it is immutable, or if the type guarantees that compose will be notified whenever its values changes
then it is mutable and compose considers it stable. his means that immutable types are effectively stable but mutable types can also be stable if they complye to notify compose
whenever their value changes. A type is unstable if Compose can't know whnen its value has changed between recompositions. 
Mutable stable types hold a contract with compose, you could implement the contract yourself or
just wrap those properties around `mutableStateOf` this creates a `SnapshotMutableState`, `mutableStateListOf` this creates `SnapshotStateLIst` (you can instantiate it directly
as opposed to `SnapshotMutableState` which is an interface), `mutableStateMapOf` this creates `SnapshotStateMap` (you can instantiate it directly), and `mutableStateSetOf`. 

Before strong skipping mode only functions with stable/immutable parameters were skippable. Skippable functions can be skipped during recompositions if their parameters have
not changed, before strong skipping mode parameters in skippable functions were compared using structural equility which means they use the `Object.equals` method, that implies
all its properties are checked for structural equality, but this can have a performance impact as for large list that are stable (immutable kotlin list and snapshotstatelist if 
passed as a snapshotstatelist are considered stable) checking every item for structural equality can consume more resources than checking for instance equality and if the collection 
was unstable which is any list that implements the `List` interface and is passed as a `List` reference can not be compared for equality and compose will recompose the composable
that receives the list as a paraemter even if the list didn't change and the recomposition was launched by another composable that lives in the same scope, as you can see
using the correct reference is important as if you pass an immutable list as an implementation of the `List` interface it would be treated as unstable. However, with strong 
skipping mode this has changed, the behavior is the same with stable collections but now unstable collections and unstable parameters are checked using instance equality, this
approach makes using unstable collections a better choice in cases where the list doesn't change often or if the items in the list are immutable also because it just checks
the instance and not each property of each item, this is why you have to know the performance implications before you annotate a class with `@immutable` or `@Stable` as it
can have a performance overhead. 

All functions in compose are marked by the compiler as restartable, skippable, or neither. We already saw that prior strong skipping mode, skippable functions are the ones with 
stable types. Restartable composables are the ones from where a recomposition can start from. All composable functions that return Unit are Restartable composables as long as they
don't do any of the following: Are inline functions, return some value. Previously strong skipping mode not all restartable functions would be skippable, but after strong skipping 
mode this has changed as all restartable functions are also skippable this is because strong skipping mode checks for instance equality of unstable types making every composable 
function skippable and also the reason why you would not want to mark every class that has an unstable list in it as stable as it is more performant to do an instance check than a 
structure equals check.

When working with collections be careful of choosing the right type, if you expect frequent changes in a large collection either by adding, removing, or editing the properties of 
the objects it contains it is better to use a collection backed by the compose snapshot system because they track each item separately and also make sure to pass them as a reference 
to the `List` interface as it will use the instance checked, if you pass it as a `SnapshotStateList` reference it will do a structure equality check because that type is stable. But 
if you just use a list without changing it or if you replace the whole list with different items then just use either an unstable list so you get instance equality or a stable list 
that is not backed by the snapshot system because reads to the snapshot system are more expensive. When fine-grained element tracking is not needed (`SnapshotStateList`), back your 
collection with a standard `MutableList` wrapped in `mutableStateOf(list, neverEqualPolicy())` and trigger recomposition using a load-bearing assignment (after you modify it off 
course, `state.value = list`). If you use `SnapshotStateList` Iterating or querying a `SnapshotStateList` (or `SnapshotStateMap`) repeatedly inside a composable registers snapshot 
read observations on each accessed index or element which would be expensive if performing repeated queries (such as checking .contains() in a loop), filtering, sorting, or 
multi-step processing on a snapshot collection, instead you should take an atomic snapshot using `.toList()` (or `.toSet()` / `.toMap()`) once at the start of the scope and perform 
operations on that read-only snapshot.

Reading Compose State properties (such as transition.currentState, scrollState.value, or state.value) multiple times in a function registers redundant snapshot lookups. Cache the 
state read into a local variable at the top of the block.

Prefer computedStateOf (Compose 1.13+) or remember { derivedStateOf { ... } } (Compose < 1.13) for simple condition checks, boolean flags, or lightweight derivations driven by 
fast-changing states (such as scroll offsets or slider positions). Use derivedStateOf when the calculation itself is computationally heavy and is read multiple times across the 
composition pass, so that the benefits of multi-read caching outweigh the cache invalidation cost.

If you pass a stable object containing a stable collection (like kotlin immutable lists) as param to a composable and that composable unwraps the collection and pass it as a param 
to another composable like `object.list` then you will have structure equality twice, so be careful with this. 

Merge related effects and state, minimize the number of remembered objects and dispatched effects to reduce slot table overhead.

The Compose compiler can only infer whether a class is stable if all of the non-primitive types that it references are either explicitly marked as stable or in a module that was 
also built with the Compose compiler.

Strong skipping mode also enables more memoization of lambdas inside composables. With strong skipping enabled, every lambda inside a composable function will be automatically 
remembered.

# Window Insets
First, `enableEdgeToEdge()` makes the system bars transparent, except in 3-button navigation mode, where it applies a translucent scrim to the navigation bar for better contrast.
Set `android:windowSoftInputMode="adjustResize"` in your Activity's `AndroidManifest.xml` entry. This setting allows your app to receive IME insets, enabling you to adjust your 
layout with padding when the on-screen keyboard appears or disappears.

If you need to go full inmversive mode
```
val windowInsetsController = WindowCompat.getInsetsController(window, window.decorView)

// Hide the system bars.
windowInsetsController.hide(WindowInsetsCompat.Type.systemBars())

// Show the system bars.
windowInsetsController.show(WindowInsetsCompat.Type.systemBars())
```

If you need to change system bar icon colors

```
// Set status bar icons to dark.
WindowCompat.getInsetsController(window, window.decorView)
    .isAppearanceLightStatusBars = true

// Set status bar icons to light.
WindowCompat.getInsetsController(window, window.decorView)
    .isAppearanceLightStatusBars = false
```

In Compose, you can handle insets using either rulers, padding modifiers (like `Modifier.statusBarsPadding()`) or inset size modifiers (like `Modifier.windowInsetsTopHeight`).

Predefined `WindowInsetsRulers` like `SafeDrawing` to `Modifier.fitInside` or `Modifier.fitOutside` to align your content with the system bars and the display cutout or create 
custom `WindowInsetsRulers`. `WindowInsetsRulers` avoid consumption complexity, It operates during the placement phase of layout. This means it completely bypasses the inset 
consumption chain and can always provide the correct, absolute positions of system bars and display cutouts, regardless of what parent layouts have done. Using the 
`Modifier.fitInside` or `Modifier.fitOutside` methods are helpful in fixing issues when ancestor Composables incorrectly consume insets. Rulers easily avoid the system bars, 
It helps your app content avoid system bars and the display cutout, and can be more straightforward than using `WindowInsets` directly. Rulers are highly customizable. They require 
that the composables is constrained, this means you must define modifiers like `Modifier.size` or `Modifier.fillMaxSize`. TBH they are not what I need if I want a lazy list to be 
rendered behind status bar. However it could be useful if I want to avoid drawing behind IME, pass it to the container that contains the input field 
`fitInside(RectRulers.innermostOf(WindowInsetsRulers.NavigationBars.current, WindowInsetsRulers.Ime.current))` 

There is convenience padding modifiers like `Modifier.safeDrawingPadding()`, `Modifier.statusBarsPadding()`, `Modifier.navigationBarsPadding()`, which you use instead of
manually configuring with `Modifier.windowInsetsPadding(WindowInsets.safeDrawing)` (applies the given window insets as padding, acting just like `Modifier.padding` would). 
You can do operations on Window insets with operators like `exclude`, `only`, turn them into padding values `asPaddingValues()`, or static methods like 
`WIndowInsets.isImeVisible`. If you have a container that is applied padding like `Modifier.statusBarsPadding()` or `Modifier.navigationBarsPadding()`, then its children 
can call `Modifier.imePadding()` so that child isn't drawn behind the IME. for lazy lists you can use `imeNestedScroll()`. Actually a lazy list could use both
`imePadding()` for padding for the bottom for the IME and `imeNestedScroll()` for scroll IME at the bottom

Some composables handle insets handle insets automatically out of the box, `Scaffold`, `NavigationBar`, `NavigationRail`, `ModalDrawerSheet`, `TopAppBar`

There are additional modifiers like `Modifier.consumeWindowInsets`, `Modifier.withConsumedWindowInsets`, `Modifier.windowInsetsStartWidth`, `Modifier.windowInsetsEndWidth`,
`Modifier.windowInsetsTopHeight` (this will set a composable height to be the same as top inset), `Modifier.windowInsetsBottomHeight`

For a Lazy list you would do something like `contentPadding = WindowInsets.safeDrawing.asPaddingValues()` this will allow the list to be drawn behind status bar, while
if you pass it to its modifier like this `Modifier.windowInsetsPadding(WindowInsets.safeDrawing)` it will not draw behind status bar when it is scrolled. 

The padding is shared in a hierarchy, for example if a lazy column has ime insets padding ( `Modifier.imePadding()`,  `Modifier.imeNestedScroll()`) and child has
`Modifier.windowInsetsBottomHeight` the child padding will be 0 when Ime shows because it knows the parent has consumed the insets already. 

However you could end up applying insets twice for example, if I do this I would be consuming those safe drawing insets twice, and the solution would be commenting
out `.consumeWindowInsets(WindowInsets.safeDrawing.asPaddingValues())`. It just tells the hierarchy that the insets have been consumed so no other children consume it

```
Box(
    modifier = Modifier
        .fillMaxSize()
        .background(Color.Cyan)
        .padding(WindowInsets.safeDrawing.asPaddingValues())
        // .consumeWindowInsets(WindowInsets.safeDrawing.asPaddingValues())
) {
    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color.Red)
            .windowInsetsPadding(WindowInsets.safeDrawing),
    ) {
        Box(Modifier.fillMaxSize().background(Color.Blue))
    }
}
```

In compose the value of insets is updated after the composition phase, but before the layout phase. This means that reading the value of insets in composition generally 
uses a value of the insets that is one frame late. The built-in modifiers described on this page are built to delay using the values of the insets until the layout phase, 
which ensures that the inset values are used on the same frame as they are updated.

