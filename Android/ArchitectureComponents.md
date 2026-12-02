Jetpack architecture components are viewmodel, lifecycleOwner, lifecycleObserver, room, LiveData, data binding, pagin, work manager. Android core architecture components are always the same 4, activity, content providers, broadcast receivers and services

# Source
Almost all(if not all) of the subjects we mention here can be found from google's [trainnig materials here](https://developer.android.com/develop#core-areas) and in the Android's documentation in the section "Design & Plan"

# Views navigation

```
  getChildFragmentManager().addOnBackStackChangedListener();
  
  requireActivity().getOnBackPressedDispatcher().addCallback();
  
  NavHostFragment.findNavController(this);
  
  NavHostFragment.findNavController(this).getCurrentBackStackEntry().getSavedStateHandle().set();
  NavHostFragment.findNavController(this).getCurrentBackStackEntry().getSavedStateHandle().getLiveData();
  NavHostFragment.findNavController(this).getPreviousBackStackEntry().getSavedStateHandle().set();
  NavHostFragment.findNavController(this).getPreviousBackStackEntry().getSavedStateHandle().getLiveData();
  
  
  NavHostFragment navHostFragment = (NavHostFragment) getSupportFragmentManager()
          .findFragmentById(R.id.nav_host_fragment);
  
  NavController navController = navHostFragment.getNavController();
  NavGraph navGraph = navController.getNavInflater().inflate(R.navigation.bottom_nav_graph);
  navGraph.setStartDestination(R.id.shop);
  navController.setGraph(navGraph);

  NavigationUI.setupWithNavController(binding.bottomNavView, navController);

  navController.addOnDestinationChangedListener(new NavController.OnDestinationChangedListener() {
     @Override
     public void onDestinationChanged(@NonNull NavController controller,
             @NonNull NavDestination destination, @Nullable Bundle arguments) {
         if(destination.getId() == R.id.full_screen_destination) {
             toolbar.setVisibility(View.GONE);
             bottomNavigationView.setVisibility(View.GONE);
         } else {
             toolbar.setVisibility(View.VISIBLE);
             bottomNavigationView.setVisibility(View.VISIBLE);
         }

        // or you could add an argument to your fragment and use it like:
        boolean showAppBar = false;
        if (arguments != null) {
            showAppBar = arguments.getBoolean("ShowAppBar", false);
        }
        if(showAppBar) {
            appBar.setVisibility(View.VISIBLE);
        } else {
            appBar.setVisibility(View.GONE);
        }
     }
  });
```

## Lower Level APIs
### FragmentManager
Is responsible for performing actions on an app's fragments, such as adding, removing, or replacing them while managing the back stack also. Each activity is associated with its own fragment manager which manages the fragments displayed inside it(`getSupportFragmentManager()`), at the same time a fragment also has a reference to two instances of fragment manager, `childFragmentManager` and `parentFragmentManager`, the former handles fragments hosted inside it(fragment inside as fragment) and the later gives a reference to the parent fragment's fragment manager(if it is a fragment inside a fragment) or the activity's fragment manager(if fragment is direct child of the activity).

#### FragmentContainerView vs Fragment(XML tag) (How to find fragments)
Both views are designed to host fragment instances, this means you can instantiate a fragment and have the instance of the fragment displayed inside one of these view groups, actually it seems like only the former is an instance of a view group and I making this assumption since I was not able to review the `Fragment` source code for some reason(my impression is that it is a special component and not exactly a view group, and also it is curious that the same component seems to be used when declaring a fragment inside a navigation graph, `navigation` tag, that is why it seems kind of special case). Theres is two ways to display fragments inside these two containers, you can do it manually or "automatically", doing it manually implies using the low level APIs yourself(`FragmentManager`), and automatic management is accomplished using jetpack's navigation component which under the hood also uses fragment manager but introduces high level APIs like `NavHost`, `NavCOntroller`, and `NavGraph`. Manually displaying a fragment inside one of these components is accomplished with the help of the corresponding fragment manager, which means that if a container is declared inside an activity then the activity's support `FragmentManager` is in charge to load the fragment that lives inside the container(`FragmentContainerView` or `Fragment`), if you intend to use the same container to display a series of fragments, like a login flow that displays different screens, transactions like `add`, `replace` will let you attach a tag to the fragment instance and this is an important detail since this tag is used by the `FragmentManager` to locate a fragment, but this is not the only way, you can also identify it by an Id, but you can not specify an Id to a fragment instance, so in this context it is best to identify a fragment by a tag because you can locate several fragments using the tag each one was introduced with at the time a transaction was processed by the fragment manager, but we also need to understand the Id property, in this context the Id we are referring to is the id of the container, if we declared that in a XML then is the `android:id` property, and if we created the container programatically then we can set the id programatically, but the point here is that the id is not the fragment that is being displayed but instead is the id of the container so if I would search the fragment by the id of the container then the fragment manager would return the latest added fragment instance and with this approach we would not be able to find other fragments in the backstack. Automatically displaying a fragment using the navigation component implies that we are using the `NavHost` which is an implementation of a fragment and inside this fragment there it exists a `NavController` which can handle a series of fragments that are declared inside a `navigation` resource(`NavGraph`) which declares `fragment`s(the same component mentioned in this pargraph earlier giving us the posibility to add an id to each fragment) and inside these `fragment`s we can declare parameters which are called navigation arguments, and `action`s which indicate how a fragment can navigate to another fragment, so in this context we can see a few things like, if our app is a single activity app then activity's support `FragmentManager` loads the `NavHostFragment` inside the container, which again is a `Fragment` instance/implementation, and in turn the `NavController` which lives inside the `NavHostFragment` uses the `NavHostFragment`'s child `FragmentManager` to start navigating through the current `NavGraph`, So for example if I wanted to find the first fragment of the first navigation graph after starting an app from the main activity then I would access the actvity's support `FragmentManager` and find the navhost fragment by the id of the container(in this case we wouldn't be able to find it by a tag since we didn't start the transaction manually we weren't able to set the tag of this fragment) with the following line `getSupportFragmentManager().findFragmentById(R.id.container_id)` the fragment returned by this call can be used in different ways in order to find an specific fragment in the backstack since it can be either casted to a regular `Fragment` instance or a `NavHostFragment` instance, if we cast it to a `Fragment` we can only access it's child `FragmentManager` and find the specific fragment by the id, if we cast it to a `NavHostFragment` we can also access the child `FragmentManager` directly and find the fragment by id. Now be aware that we can have the container automatically create, load and display an instance of the desired fragment by specificying its `android:name` attribute which is the fully qualified class name of the fragment we want it to display, when using nav component it is the `NavHostFragment` qualified name and also we can set up an initial navgraph, with `app:navGraph`, additionally we can should set up the `app:defaultNavHost` property, otherwise we need to start a transaction and commit it all manually in either use case of navigation options. There is another thing we may want to do, maybe we don't need to get the instance of a fragment but maybe just verify if a screen is in the backstack which inherently means it was previously visited and we still can return to it if we wanted, or what is the current fragment being displayed and here we can use two APIs which again are separated by low level and high level using a `FragmentManager` we can verify if a fragment instance exists, if doing it all manually we have the `FragmentManager.BackStackEntry` API which represents a transaction that already happened, and in the navigation component context we could use the `NavDestionation` API which represents a screen/fragment we could go to, have already went to, or the screen we currently are. In either case these two APIs can verify against an id property which are not defined nor generated the same way. Manually the id of a `BackStackEntry` is defined when starting a transaction using `addToBackStack(String name)` but is actually transformed into an `int` value and returned by the `commit()` method when committing a transaction, this means we could store the `int` returned by the `commit` method to identify the entry later, but we would need to compare the id property of all entries one by one to find it since we only have two methods to interact with the `BackStackEntry` without modifiying it from a `FragmentManager`, `getBackStackEntryAt(int index)` and `getBackStackEntryCount()`. If using the navigation component we can use the `NavDestination` API but the only convenience method we can find lives in `NavController` objects and is `getCurrentDestination()` which lets us access to the id property of the returned `NavDestionation` object returned by it and this id represents the value generated from the `android:id` property that lives inside a `fragment` tag inside the `navigation` tag(`NavGraph`) so this means that in automatic navigation it is easier to know if the current fragment being displayed is the one we want with code like `navControllerInstance.getCurrentDestination().getId() == R.id.name_of_framgnet_inside_navgraph` 

## High Level APIs
### Navigation Library/Navigation Component three main parts
* **Navigation Graph**
* **NavHost(NavHostFramgnet)**: Is the container for all navigation within a specific area of the app's UI. It is basically a view of type `Framgnet`(this is what was used previously) or `FragmentContainrView`(this is the preffered type now a days) by its own those views are just views but to make it a navhost you need to specify the properties `android:name="androidx.navigation.fragment.NavHostFragment"`, `app:defaultNavHost="true"` this one enables NavHost to intercept the system back button presses, and `app:navGraph="@navigation/nav_graph"`, you should be able to set these properties programatically also. Basically fragments are replaced in and out of this view. This is also associated with the activitys fragment manager, and at the same time it associates the `NavController` in it, this means you can find the nav host using the fragment manager and you can find the nav controller from the nav host.
* **NavController**: It is responsible for managing fragments within an Activity, it actually uses `FragmentManager` under the hood

## [Navigation best practices for multi-module projects](https://developer.android.com/guide/navigation/integrations/multi-module)
Since we're talking about modules/modularization and the UI layer(navigation code/logic lives in this layer) we will talk about feature modules, but that could mean different things depending on the context so, in this context a feature module is a module that encapsulates a distinct part of your application’s functionality. However, "feature module" is a term that is also used in the Play Feature Delivery describing a module that can be delivered conditionally or downloaded on-demand.

Feature modules are modules focused around one feature and provides a single navigation graph that encapsulates all of the destinations needed to implement that feature. Feature modules are included, either directly or indirectly, into your app module. The app module is responsible for providing the complete graph for your app and adding the NavHost to your UI. Use the `<include />` tag in your app module's to add the feature modules nav graphs to your main nav graph. After the main nav graph is created and compose by all other nav graphs in the feature modules you can create nav actions in the main nav graph. Common set of destinations, such as a login graph, should be added to your app module's navigation graph instead of each feature nav graph. Each feature module can then navigate across feature modules to navigate to those common destinations.

If your app's top-level destinations are composed of UI elements provided by feature modules, the app module is a natural place to put the top-level navigation and UI elements and when this is true you can use `NavigationUI` to tie destinations to menu items of a `BottomNavigationView` if the ID of the item matches the ID of a destination(you can match a graph's id or the id of a fragment in a graph), then you can let `NavigationUI` handle the `BottomNavigationView` navigation with the following code

```
 NavigationUI.setupWithNavController(bottomNav, navController);
```

it's generally bad practice for your app module to have a hard dependency on a specific destination embedded deeply within your feature modules' navigation graph. In most cases, you want your app module to know only about the entry point to any embedded or included navigation graphs (this applies outside of feature modules too). If you need to link to a destination deep within your library's navigation graph, the preferred way to do this is by using a deep link. Deep linking is also the only way for a library to navigate to a destination in another library's navigation graph.

Again, to navigate across independent/different feature modules use "Deep links", you can use either implicit or explicit deep links, the difference is when using implicit the back stack is not reset unlike explicit deep link navigation, where the back stack is replaced when navigating. Implicit use an URI and explicit use a pending intent.

It is strongly recommended to always use the default launchMode of `standard` in the declaration of the activity's in the manifest file when using Navigation. When using `standard` launch mode, Navigation automatically handles deep links by calling `handleDeepLink()` to process any explicit or implicit deep links within the Intent. However, this does not happen automatically if the Activity is re-used when using an alternate launchMode such as `singleTop`. In this case, it is necessary to manually call `handleDeepLink()` in `onNewIntent()`

## [NavigationUI](https://developer.android.com/guide/navigation/integrations/ui)
Contains static methods that manage navigation with the top app bar, the navigation drawer, and bottom navigation. Views that can be integrated with NavController are: TopAppBar/Toolbar/ ActionBar, CollapsingToolbarLayout, AppBarLayout, DrawerLayout with NavigationView, and BottomNavigationView. `NavigationUI` uses `NavController`'s callback/listener called `OnDestinationChangedListener` to make these common UI components navigation-aware.

With the top app bar `NavigationUI` uses the destination labels from your navigation graph to keep the title of the top app bar up-to-date.

```
AppBarConfiguration appBarConfiguration =
            new AppBarConfiguration.Builder(navController.getGraph()).build();
// or
AppBarConfiguration appBarConfiguration =
        new AppBarConfiguration.Builder(R.id.main, R.id.profile).build();

// or ir you want Navigation button to appear as an Up button for all destinations
// you may need the following set up if you need to navigate back to a previous activity from the top level destination fragment in other activity

AppBarConfiguration appBarConfiguration = new AppBarConfiguration.Builder()
        .setFallbackOnNavigateUpListener(::onSupportNavigateUp)
        .build();
    
NavigationUI.setupWithNavController(toolbar, navController, appBarConfiguration);

// for collapsing tool bars
NavigationUI.setupWithNavController(layout, toolbar, navController, appBarConfiguration);
```

Having a top app bar in the activity works well when the app bar's layout is similar in all destinations of the app. If, however, your top app bar changes across destinations, then consider removing the top app bar from the activity and instead you should define it in each destination fragment. This means you'd declare a `Toolbar` and possible variations with `AppBarLayout` accordingly in each fragment and then in the `onViewCreated` method link those views with the navigation controller with `NavigationUI.setupWithNavController`. This will result in the app bar animating with the rest of the layout during fragment transitions when a fragment transition is set.

We have seen how to set up the top app bar, but what about navigation drawers and bottom navigation, as we mentioned before we can also set up the nav controller with those views also, but first we need to know that under the hood they use a `menu` component and is that menu component which will helps us link and navigate to a destination in the nav graph. The secret is we should match the below ids

```
in the nav graph

<fragment android:id="@+id/matching_id"
       android:label="@string/details"
       android:name="com.example.android.myapp.DetailsFragment" />
```

```
In a menu, its item id has to match the destination we want to navigate to id
 <item
      android:id="@+id/matching_id"
      android:icon="@drawable/ic_details"
      android:title="@string/details" />
```

An alternative scenerario to link menu items and destination in the nav graph is when the menu was added via the Activity's `onCreateOptionsMenu()` or a fragments callback, then you need to do this

```
// from a fragment

@Override
public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {
    super.onViewCreated(view, savedInstanceState);

    // Get MenuHost from the activity
    MenuHost menuHost = requireActivity();

    // Add a MenuProvider tied to the fragment's lifecycle
    menuHost.addMenuProvider(new MenuProvider() {
        @Override
        public void onCreateMenu(@NonNull Menu menu, @NonNull MenuInflater menuInflater) {
            menuInflater.inflate(R.menu.my_fragment_menu, menu);
        }

        @Override
        public boolean onMenuItemSelected(@NonNull MenuItem menuItem) {
            NavController navController = Navigation.findNavController(this, R.id.nav_host_fragment);

            return NavigationUI.onNavDestinationSelected(item, navController) || super.onMenuItemSelected(item);
        }
    }, getViewLifecycleOwner(), Lifecycle.State.RESUMED);
}


// from an Activity
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    MenuInflater inflater = getMenuInflater();
    inflater.inflate(R.menu.game_menu, menu);
    return true;
}

@Override
public boolean onOptionsItemSelected(MenuItem item) {
    NavController navController = Navigation.findNavController(this, R.id.nav_host_fragment);
    return NavigationUI.onNavDestinationSelected(item, navController)
            || super.onOptionsItemSelected(item);
}
```

After these values match then, for a drawer, first create the views, usually you would create a `DrawerLayout` inside it you have two items, `FragmentContainerView` and `NavigationView`(this is the actual drawer), then connect/link your drawer to your nav graph with

```
AppBarConfiguration appBarConfiguration =
        new AppBarConfiguration.Builder(navController.getGraph())
            .setDrawerLayout(drawerLayout)
            .build();

NavHostFragment navHostFragment = supportFragmentManager.findFragmentById(R.id.nav_host_fragment);
NavController navController = navHostFragment.getNavController();
NavigationView navView = findViewById(R.id.nav_view);
NavigationUI.setupWithNavController(navView, navController);
```

After you do this, the top app bar helpers automatically transition between the drawer icon and the Up icon as the current destination changes. You don't need to use ActionBarDrawerToggle. Remember to link your menu items to the destinations in the graph as explained above.

The last view we could configure with the graph is `BottomNavigationView`, so first, just add it to xml, then just do the following, and remember to link the menu items with the destinations in the nav graph as described above

```
NavHostFragment navHostFragment = supportFragmentManager.findFragmentById(R.id.nav_host_fragment);
    NavController navController = navHostFragment.getNavController();
    BottomNavigationView bottomNav = findViewById(R.id.bottom_nav);
    NavigationUI.setupWithNavController(bottomNav, navController);
```

# Itent and Intent Filters
Using an implicit intent to start a service is a security hazard

## [Check for unsafe intent launches](https://developer.android.com/guide/components/intents-filters#CheckForUnsafeIntentLaunches)
Configure your VmPolicy, with the below code. If your app targets Android 12 and uses the detectAll() method in its VmPolicy definition, the detectUnsafeIntentLaunch() method is called automatically.
```
fun onCreate() {
    StrictMode.setVmPolicy(VmPolicy.Builder()
        // Other StrictMode checks that you've previously added.
        // ...
        .detectUnsafeIntentLaunch()
        .penaltyLog()
        // Consider also adding penaltyDeath()
        .build())
}
```

you can check an activity will be resolved by an intent before launching it with the below code
```
if (sendIntent.resolveActivity(getPackageManager()) != null) {
    startActivity(chooser);
}
```

For all activities, you must declare your intent filters in the manifest file. However, filters for broadcast receivers can be registered dynamically by calling registerReceiver(). You can then unregister the receiver with unregisterReceiver(). Doing so allows your app to listen for specific broadcasts during only a specified period of time while your app is running.

In apps manifest you usually see the below tags, below you have an expalnation of what they do

* The ACTION_MAIN action indicates this is the main entry point and does not expect any intent data.

* The CATEGORY_LAUNCHER category indicates that this activity's icon should be placed in the system's app launcher. If the <activity> element does not specify an icon with icon, then the system uses the icon from the <application> element.

These two must be paired together in order for the activity to appear in the app launcher.

If your app targets Android 13 or higher, all intents originating from external apps are delivered to an exported component of your app only if that intent matches the actions and categories of an <intent-filter> element that your app declares. This behavior occurs regardless of the sending app's target SDK version.

In the following cases, intent matching isn't enforced:

* Intents delivered to components that don't declare any intent filters.
* Intents originating from within the same app.
* Intents originating from the system; that is, intents being sent from the "system UID" (uid=1000). System apps include system_server and apps that set android:sharedUserId to android.uid.system.
* Intents originating from root.

## Pending Intents
A PendingIntent object is a wrapper around an Intent object. The primary purpose of a PendingIntent is to grant permission to a foreign application to use the contained Intent as if it were executed from your app's own process.

Major use cases for a pending intent include the following:

* Declaring an intent to be executed when the user performs an action with your Notification (the Android system's NotificationManager executes the Intent).
* Declaring an intent to be executed when the user performs an action with your App Widget (the Home screen app executes the Intent).
* Declaring an intent to be executed at a specified future time (the Android system's AlarmManager executes the Intent).

You create pending intents with the below methods, note pending intents are not exectuded like intents do with functions like "startActivity", instead you must declare the intended component type when you create the PendingIntent by calling the respective creator method:

* PendingIntent.getActivity() for an Intent that starts an Activity.

* PendingIntent.getService() for an Intent that starts a Service.

* PendingIntent.getBroadcast() for an Intent that starts a BroadcastReceiver.


If your app targets Android 12 or higher, you must specify the mutability of each PendingIntent object that your app creates. To declare that a given PendingIntent object is mutable or immutable, use the PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_IMMUTABLE flag, respectively.

In most cases, your app should create immutable PendingIntent objects, as shown in the following code snippet. If a PendingIntent object is immutable, then other apps cannot modify the intent to adjust the result of invoking the intent.

However, certain use cases require mutable PendingIntent objects instead:

* Supporting direct reply actions in notifications. The direct reply requires a change to the clip data in the PendingIntent object that's associated with the reply. Usually, you request this change by passing FILL_IN_CLIP_DATA as a flag to the fillIn() method.
* Associating notifications with the Android Auto framework, using instances of CarAppExtender.
* Placing conversations in bubbles using instances of PendingIntent. A mutable PendingIntent object allows the system to apply the correct flags, such as FLAG_ACTIVITY_MULTIPLE_TASK and FLAG_ACTIVITY_NEW_DOCUMENT.
* Requesting device location information by calling requestLocationUpdates() or similar APIs. The mutable PendingIntent object allows the system to add intent extras that represent location lifecycle events. These events include a change in location and a provider becoming available.
* Scheduling alarms using AlarmManager. The mutable PendingIntent object allows the system to add the EXTRA_ALARM_COUNT intent extra. This extra represents the number of times that a repeating alarm has been triggered. By containing this extra, the intent can accurately notify an app as to whether a repeating alarm was triggered multiple times, such as when the device was asleep.

If your app creates a mutable PendingIntent object, it's strongly recommended that you use an explicit intent and fill in the ComponentName. That way, whenever another app invokes the PendingIntent and passes control back to your app, the same component in your app always starts.

### Use explicit intents within pending intents
To better define how other apps can use your app's pending intents, always wrap a pending intent around an explicit intent. To help follow this best practice, do the following:

* Check that the action, package, and component fields of the base intent are set.
* Use FLAG_IMMUTABLE, added in Android 6.0 (API level 23), to create pending intents. This flag prevents apps that receive a PendingIntent from filling in unpopulated properties. If your app's minSdkVersion is 22 or lower, you can provide safety and compatibility together by just checking if the SDK version is greater or equal to version 23(add flag) if lower jsut create the pending intent

In this document we also learn about **Intent resolution**. If an Intent does not specify an action, it passes the test as long as the filter contains at least one action.

For an intent to pass the category test, every category in the Intent must match a category in the filter. The reverse is not necessary.  Therefore, an intent with no categories always passes this test, regardless of what categories are declared in the filter.

ndroid automatically applies the CATEGORY_DEFAULT category to all implicit intents passed to startActivity() and startActivityForResult(). If you want your activity to receive implicit intents, it must include a category for "android.intent.category.DEFAULT" in its intent filters

queryIntentActivities() returns a list of all activities that can perform the intent passed as an argument, and queryIntentServices() returns a similar list of services. Neither method activates the components; they just list the ones that can respond. There's a similar method, queryBroadcastReceivers(), for broadcast receivers.

## [Package visibility filtering on Android](https://developer.android.com/training/package-visibility)

 ## A nice example
 Find it [here](https://android-developers.googleblog.com/2009/11/integrating-application-with-intents.html)

 # [Storage](https://youtu.be/jcO6p5TlcGs?si=zQejTLNS7888BXVP)
 There are three fundamental ways to save data on the device:

* Internal storage: You access it with `val file = File(context.filesDir, "myFile.txt")` or with `context.cacheDir`, it is stored in `/data/data/<your_app's_package_name>`, don't require permissions, files here are
  encrypted by default. 
* External storage: You access it with `val file = File(context.getExternalFilesDir(null), "myFile.txt")` or with `context.externalCacheDir`, it is stored in `/storage/emulated/0/Android/data/<your_app's_package_name>`
  in emulators and `/storage/self/primary/Android/data/<your_app's_package_name>/files` in physical devices. Prior API 29 you need `READ_EXTERNAL_STORAGE` and `WRITE_EXTERNAL_STORAGE` (in manifesta and request at runtime, after API 29
  you have scoped access so you can access your app's external storage. So up until this point we have talked about internal and external storage but these two are only for app-specific files,
  BTW according to the documentation you don't need permissions for interacting with app-specific files no matter if they live in the external or internal storage. There is also a shared
  space in internal and external storage which you interact using APIs like `MediaStore` or `Storage Acess Framework`. In media store you just choose the space you want to store your file and it is automatically stored
  in the shared space of either
  external or internal storage. Shared storage is in different places, 
* Content providers

Note: don't be confused by the word "external" here. This directory can better be thought as media/shared storage. It is a filesystem that can hold a relatively large amount of data 
and that is shared across all applications (does not enforce permissions). Traditionally this is an SD card, but it may also be implemented as built-in storage in a device that is 
distinct from the protected internal storage and can be mounted as a filesystem on a computer.

Android's file system provide the following types of storage to save your app data

* App-specific storage: Store files that are meant for your app's use only, either in dedicated directories within an internal storage volume or different dedicated directories within external storage. Use the directories within internal storage to save sensitive information that other apps shouldn't access.
* Shared storage: Store files that your app intends to share with other apps, including media, documents, and other files. consider using a content provider instead, which offers read and write permissions to other apps and can make dynamic permission grants on a case-by-case basis, this means you can use the app specific storage option and make it "public" through a content provider for control on who and when can access.
* Preferences: Store private, primitive data in key-value pairs.
* Databases: Store structured data in a private database using the Room persistence library.

The characteristics of these options are summarized in the following table:

|  | Type of content | Access method | Permissions needed |	Can other apps access? | Files removed on app uninstall? |
|--| --------------- | ------------- | ------------------ | ---------------------- | ------------------------------- |
| App-specific files |	Files meant for your app's use only |	From internal storage, `getFilesDir()` or `getCacheDir()`. From external storage, `getExternalFilesDir()` or `getExternalCacheDir()` | Never needed for internal storage. Not needed for external storage when your app is used on devices that run Android 4.4 (API level 19) or higher| No |	Yes |
| Media |	Shareable media files (images, audio files, videos) |	`MediaStore` API | `READ_EXTERNAL_STORAGE` when accessing other apps' files on Android 11 (API level 30) or higher. `READ_EXTERNAL_STORAGE` or` WRITE_EXTERNAL_STORAGE` when accessing other apps' files on Android 10 (API level 29). Permissions are required for all files on Android 9 (API level 28) or lower | Yes, though the other app needs the `READ_EXTERNAL_STORAGE` permission | No |
| Documents and other files |	Other types of shareable content, including downloaded files | Storage Access Framework	| None | Yes, through the system file picker | No |
| App preferences |	Key-value pairs |	Jetpack Preferences library |	None | No |	Yes |
| Database | Structured data | Room persistence library |	None | No | Yes |

If your app's basic functionality requires certain data, such as when your app is starting up, place the data within internal storage directory or a database. App-specific files that are stored in external storage aren't always accessible because some devices allow users to remove a physical device that corresponds to external storage.

## Cateogries of Storage Locations
Android provides two types of physical storage locations: internal storage and external storage.

Android represents external storage devices using a path, however the exact location of where your files can be saved might vary across devices. For this reason, don't use hard-coded file paths. To avoid accidental disclosure of information, don't use predictable patterns to filenames in ways that could reveal the kinds of information found within a file.

Apps themselves are stored within internal storage by default. If your APK size is very large, however, you can indicate a preference within your app's manifest file to install your app on external storage instead:

```
<manifest ...
  android:installLocation="preferExternal">
  ...
</manifest>
```
## Permissions and access to external storage
Android defines the following storage-related permissions: `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, and `MANAGE_EXTERNAL_STORAGE`.

The approach to access to storage in Android has changed, previously you had to declare the permissions to read write any file outside the app-specific directories on external storage. More recent versions of Android rely more on a file's purpose than its location for determining an app's ability to access, and write to, a given file. In particular, if your app targets Android 11 (API level 30) or higher, the WRITE_EXTERNAL_STORAGE permission doesn't have any effect on your app's access to storage.

Android 11 introduces the `MANAGE_EXTERNAL_STORAGE` permission, which provides write access to files outside the app-specific directory and `MediaStore`. Most apps doesn't actually need this permission but if you need it then search for a guide on how to manage all files on a storage device.

Apps that target Android 10 (API level 29) and higher are given scoped access into external storage, or scoped storage, by default, this means they only have access to the app-specific directory on external storage, as well as specific types of media that the app has created.

## Shared Storage
As mentioned before shared storage exists in both, internal and external storage. The way you interact with shared storage is using `MediaStore`, There is also some other type of shared
storage which is provided by the `Storage Access Framework`, it doesn't follow the external vs internal storage categories nor the shared vs app-specific model, it allows you to access
all `DocumentProviders` which you can also define and fetch from there, actually the `Downloads`, `Audio`, `Images` directories in the phone can be queried using this APIs, so in a way
it is accessing the external storage shared files, however this API was created before the concept of scoped storage and `MediaStore`, but you might still want to use it if you want to 
create a backwards compatible solution if you are supporting access to downloads, or recordings directories in API levels equal or lower than 28, as MediaStore doesn't have support
to this directories in those versions. If your app wants to access a file within the `MediaStore.Downloads` collection that your app didn't create, you must use the Storage Access 
Framework. To learn more about how to use this framework, see Access documents and other files from shared storage.

Even though you can get access to the external storage shared directory with `Environment.getExternalStoragePublicDirectory(null)`, it seems like you can not get access to the internal
storage shared directoy without `MediaStore`, the required permissions to read and write to external or internal shared storage change based on the android version as mentioned above, 
and even when using `MediaStore` you need them as you may be reading and writing files that your app didn't create so basically for using `MediaStore` if you're only reading for example
photos that your app takes you don't need the permission but if you're reading form the shared storaged files that your app didn't create you need the permissions mentioned
above to be able to read from shared storage. BTW it seems like shared storage always lives somewhere in the `storage` directory, in some cases in the `emulated` or in other in the `self`

## Use Cases
Check the [storage use cases and best practices](https://developer.android.com/training/data-storage/use-cases) guide for examples.

### Get Media Files From Shared Storage
Before `MediaStore` Apps could directly query, read, and write paths like `/sdcard/` or `Environment.getExternalStorageDirectory()` using the `File` class or native `fopen()` calls without going through a
database index (media store exposes a database that has all the files info through a content provider so yes it is pretty much a database). It seems like there weren't all the permissions we have now, there
only where broad permissions to either read any files or write to write anywhere. But now a days you have the `MediaStore` which can really help because it centralizes files info. As already mentioned, there
is internal and external storage, internal refers to app-specific files, these are encrypted automatically and only the app that owns those files can access them, however if the app is deleted thse files are
also deleted. External storage refers to a common space, you can have app specific files in this external storage that only that app can access (this is what android calls scoped storage, it refers to the capability
of creating app specific files in the shared space called external storage) the difference between app specific files created in the internal storage and external storage is that when app is uninstalled only
internal storage app-specific files are deleted while app-specific files in the external storage are not deleted. However the external storage has a shared space also, here you should store files that you want
other apps to be able to use. `MediaStore` can help you comply to this structure/rules. `MediaStore` is really helpful because if you'd want to access to media in the internal storage of the system you can access
all the media information even if those files are stored in different directories (I'm saying that the system also has internal storage that you may not be aware of and can access to but its internal sotrage
is all over the place, you can access to the system's internal storage media files using an app that doesn't have any internal storage files, you'd be seeing only at the system's internal storage either 
images, videos, etc I still need to verify if this is the case after I add an app-specific file in the in the app's internal storage), if you'd want to access them "manually" you'd have to know each one's 
location. But before using `MediaStore` you need to request permissions. The broad permissions `READ_EXTERNAL_STORAGE` or `WRITE_EXTERNAL_STORAGE` is what was added in API level 16 (android 4) but before 
Android 19 it was not enforced and apps had access to read and/or write to external storage, after API 19 (Android 4) all the way up to API 32 (Android 12, inclusive, not exclusive) apps needed to request 
this permissions to be able to either write or read to external storage, so if you app offers support to api level lower than API 33 but also to API levels higher than 33 then you need to declare it like this

```
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
``` 

For anythign higher than API 32 you need to be more specific and say what you're trying to interact with (either images, videos, audio) like this
```
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
```

However beware that this permissions is only granted to apps who's core functionality needs broad access to the specified category (images, videos, ect), otherwise you should use other solutions that we will
see more in detail later (Photo Picker, Storage Access Framework or SAF in short). However starting Android 14 when you request access to media either in external or internal storage the user can authorize
access to either all the media type you requested or limited access in which case the user needs to select the files it wants to expose to your app 
[as explained here](https://developer.android.com/about/versions/14/changes/partial-photo-video-access#app-gallery-picker), for this you need the following permission

```
<uses-permission android:name="android.permission.READ_MEDIA_VISUAL_USER_SELECTED" />
```

this means your app min sdk is greater or equal to API 33, and the target SDK is greater or equal to 34, then you need to request the last two permissions I mentioned, if you have support for a min sdk that is
higher than 19 but less than 33 and target SDK is equal or greater than 34 then you need to declare all three permissions. However this last one is a little "special" because if you'd launch an activity
for result only for `READ_MEDIA_IMAGES` in SDK levels equal or greater than 34 the displayed dialog by default will let the user have the option to choose a selection of files he wants to allow, or allow access
to all, but what I want to focus on is the new ability of being able to hand pick the files I want to give access to, but here it comes the special behavior, if I only request that permission when I try
to launch the activity result again the dialog that lets me hand-pick the files I want to let the app have access to won't be shown again, while if I request both (mutliple permissions) then It would show the
user the dialog that allows to edit the hand-picked files again.

After you declare the permissions, of course the next step is request permissions. So I'm showing the full code and explain it a little more bleow it. As you can see media store is pretty much the Uri you pass
to a content resolver

```
var pictures by remember { mutableStateOf(emptyList<String>()) }
val contentResolver = LocalActivity.current?.application?.contentResolver

val requestPermissions = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.RequestMultiplePermissions(),
        onResult = { isGranted ->
            if (isGranted) {
              contentResolver?.apply {

                  val collection = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
                      MediaStore.Images.Media.getContentUri(
                          MediaStore.VOLUME_EXTERNAL
                      )
                  } else {
                      MediaStore.Images.Media.EXTERNAL_CONTENT_URI
                  }
          
                  this.query(
                      collection,
                      arrayOf(
                          MediaStore.Images.Media._ID,
                          MediaStore.Images.Media.DISPLAY_NAME,
                          MediaStore.Images.Media.RELATIVE_PATH,
                          MediaStore.Images.Media.DATA
                      ),
                      null,
                      null,
                      MediaStore.Images.Media.DATE_ADDED + " DESC"
                  )?.use { cursor ->
                      Log.d("MediaStore ${cursor.position}", "${cursor.columnNames.contentToString()} ${cursor.extras}")
          
                      picture = buildList {
          
                          while (cursor.moveToNext()) {
                              val id = cursor.getLong( cursor.getColumnIndexOrThrow(MediaStore.Images.Media._ID))
                              val name =
                                  cursor.getString(cursor.getColumnIndexOrThrow(MediaStore.Images.Media.DISPLAY_NAME))
          
                              val imageUri = Uri.withAppendedPath(collection, id.toString())
                              // val anotherWayToFormUri = ContentUris.withAppendedId(collection, id)
          
                              Log.d("MediaStore", "Image: " + name + ", URI: " + imageUri)
                              Log.d("MediaStore", "name=${cursor.getString(1)}")
                              Log.d("MediaStore", "relative=${cursor.getString(2)}")
                              Log.d("MediaStore", "path=${cursor.getString(3)}")
                              add(imageUri.toString())
                          }
                      }
                  }
              }
            }
        }
    )

    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE) {
        requestPermissions.launch(arrayOf(READ_MEDIA_IMAGES, READ_MEDIA_VISUAL_USER_SELECTED))
    } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        requestPermissions.launch(arrayOf(READ_MEDIA_IMAGES))
    } else {
        requestPermissions.launch(arrayOf(READ_EXTERNAL_STORAGE))
    }
```

This code snippet is simplified to illustrate how to interact with `MediaStore`. In a production-ready app, use pagination with something like the Paging library to help ensure good performance.

As of Android 10 (API level 29), apps no longer need storage permissions to add files to shared storage. For lower API level I think you will need the `WRITE_EXTERNAL_STORAGE` in manifest and runtime
for writing to shared or app-specific external storage. In Android 14 / API 34 if the user selects the option "select photos and videos" to grant access to media when your app moves to the background, 
or when the user actively kills your app, the system eventually denies these permissions. This behavior is just like other one-time permissions.

Apps on Android 15+ and on Android 14 with Google Play system updates support can query the last selection of images and videos made by the user on partial access by enabling 
the `QUERY_ARG_LATEST_SELECTION_ONLY`

```
val isCompatible = Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE &&
            SdkExtensions.getExtensionVersion(Build.VERSION_CODES.UPSIDE_DOWN_CAKE) >= 12

val queryArgs = when {
    Build.VERSION.SDK_INT >= Build.VERSION_CODES.VANILLA_ICE_CREAM || isCompatible-> {
        Bundle().also { bundle ->
            bundle.putString(QUERY_ARG_SQL_SORT_ORDER, "${MediaStore.Images.Media.DATE_ADDED} DESC")
            bundle.putBoolean(MediaStore.QUERY_ARG_LATEST_SELECTION_ONLY, true)
        }
    }
    else -> null
}

// in the previous signature of query you can separate the keys into an array and pass it to the selection argument and the values into the seletionArgs array argumetn
```

As I already mentioned If I would access media store internal storage but my app doesn't have internal storage files then I would see system's internal storage only, if my app had internal storage I
should see my app's and system's internal storage, remember app can also have app-specific files in the external storage so I still haveto experiment to see if I would see all three, app's specific files
in the internal and external storage plus system's internal storage. If I access external storage would I see my app's specific files in the external storage plus shared space that lives in the external
storage, for example in the previous code the external storage would show me the gallery's photos.

Now about the columns I can select [there is a lot](https://developer.android.com/reference/kotlin/android/provider/MediaStore.MediaColumns) of them. Use `MediaColumns.DATA` to get the absolute file 
system path to the media item on disk. Note: When you access an existing media file, you can use the value of the `DATA` column in your logic. That's because this value has a valid path. However, don't 
assume that the file is always available. Be prepared to handle any file-based I/O errors that could occur. To create or update a media file, on the other hand, don't use the `DATA` column. Instead, use 
the `DISPLAY_NAME` and `RELATIVE_PATH` columns. the `DATA` column will return something like "path=/prism/media/carriers/PGU/wallpaper/default_wallpaper/default_wallpaper.jpg". the `_ID` is a GUID, not the
file name though, `DISPLAY_NAME` is the actual name "default_wallpaper.jpg", `RELATIVE_PATH` is returning null in system's internal storage images, the `_ID` would be something like "153" and the Uri we
form here would be something like "content://media/internal/images/media/153". In the external storage In the relative path I do get somehting like `relative=DCIM/Screenshots/`

It is said that an app can not write to internal storage but that is no what I understood and it seems like internal storage is for system and OEM only, it means that it is read-only, according to what I 
see now is that external storage is what the app should be interacting with, this space can be read and write.

You should load thumbnails as it is more efficient than loading the files themselves

```
val thumbnail: Bitmap =
        applicationContext.contentResolver.loadThumbnail(
        content-uri, Size(640, 480), null)
```

[Import a single image](https://developer.android.com/training/data-storage/use-cases#media-import-system), Use the `ACTION_GET_CONTENT` intent, which asks the user to pick an image to import. When you want to 
capture a single image to use in your app (for example, to use as the photo for a user's profile), use the `ACTION_IMAGE_CAPTURE` intent to ask the user to take a photo using the device's camera. The system 
stores the captured photo in the `MediaStore.Images` table, however you can actually edit how this behaves but you actually would rather using 
`rememberLauncherForActivityResult(contract = ActivityResultContracts.TakePicture()) { _ -> }` which you can then pass actually a Uri when calling `launch` on it, it actually uses `ACTION_IMAGE_CAPTURE` intent
under the hood, I could do it manually but in compose you may rather this contract method as it will allow you to store it in other locaiton instead of directly to media store for example you can store it in
a cache directory.

Use the `insert()` method to add records directly into the MediaStore. But to share with a specific app Use the Android `FileProvider` component,

See [here](https://developer.android.com/training/data-storage/use-cases#handle-app-specific-files) for a little more info about external and internal storage specific to an app.

## Viewing Your App Files in AS
Use the Android Studio's `Device Explorer` for exploring a device's files, the following directories are particularly useful:

* `data/data/<app_name>/`: Contains data files for your app stored on internal storage.
* `sdcard/`: Contains user files stored on external user storage (pictures, etc.).

## Access app-specific files
You can store(read/write) your app's specific files in the following locations:

* **Internal storage directories**: These directories include both a dedicated location for storing persistent files, and another location for storing cache data. On Android 10 (API level 29) and higher, these locations are encrypted. No other app can access this files
* **External storage directories**: Has two locations as the internal storage, a location for persisten files and another for cache data, the difference is that is not encypted and it's possible for other apps to access these files if they have the propper permissions, however the files store on those locations are meant to be used by your app only. If you want to share files then store them in the shared storage part of the external storage

When the user uninstalls your app, the files saved in app-specific storage are removed. 

### Internal storage
Internal directories tend to be small. Before writing app-specific files to internal storage, your app should [query the free](#quer-free-space) space on the device.

* [Access and store files](https://developer.android.com/training/data-storage/app-specific#internal-access-store-files)
* [Create Cache Files](https://developer.android.com/training/data-storage/app-specific#internal-create-cache):  cache directory is designed to store a small amount of your app's sensitive data. To determine how much cache space is currently available for your app, call `getCacheQuotaBytes()`. You should always maintain your app's cache files within internal storage.
* [Remove cache files](https://developer.android.com/training/data-storage/app-specific#internal-remove-cache)

### External Storage
On Android 4.4 (API level 19) or higher, your app doesn't need to request any storage-related permissions to access app-specific directories within external storage. Adding files to
the shared external storage on android 9 and above doesn't require any permissions, this is thanks to scope storage, thanks to scoped storage you will be able to access the files your
app adds to the external shared storage as well as app specific files in either external or internal storage

On devices that run Android 9 (API level 28) or lower, your app can access the app-specific files that belong to other apps, provided that your app has the appropriate storage permissions. apps that target Android 10 (API level 29) and higher are given scoped access into external storage, or scoped storage, by default. When scoped storage is enabled, apps cannot access the app-specific directories that belong to other apps.

 Don't store executables or class files on external storage prior to dynamic loading. If your app does retrieve executable files from external storage, make sure the files are signed and cryptographically verified prior to dynamic loading(taken from "security checklist" documentation).

#### Verify that Storage is Available
Verify that the volume is accessible before trying to read app-specific data from, or write app-specific data to, external storage.

```
// Checks if a volume containing external storage is available
// for read and write.
private boolean isExternalStorageWritable() {
    return Environment.getExternalStorageState().equals(Environment.MEDIA_MOUNTED);
}

// Checks if a volume containing external storage is available to at least read.
private boolean isExternalStorageReadable() {
     return Environment.getExternalStorageState().equals(Environment.MEDIA_MOUNTED) ||
            Environment.getExternalStorageState().equals(Environment.MEDIA_MOUNTED_READ_ONLY);
}
```

On devices without removable external storage, use the following command to enable a virtual volume for testing your external storage availability logic:

```
adb shell sm set-virtual-disk true
```

There can be more than one external storage unit and even an external storage can be created from a partition in the local storage, so to access the right external storage unit/partition, use the below code
```
File[] externalStorageVolumes =
        ContextCompat.getExternalFilesDirs(getApplicationContext(), null);
File primaryExternalStorage = externalStorageVolumes[0];
```

Chek more:
* [Access persistent files](https://developer.android.com/training/data-storage/app-specific#external-access-files)
* [Create Cache Files](https://developer.android.com/training/data-storage/app-specific#external-cache-create)
* [Remove Cache Files](https://developer.android.com/training/data-storage/app-specific#external-cache-remove)

If you ever add a file to the external shared storage "manually" (without using media store content provider) using similar code to below

```
val type = Environment.DIRECTORY_PICKTURES
val target = Environment.getExternalStoragePublicDirectory(type)
val newImage = File(target, "new-image.jpg")
```

Then we have to use `MediaScannerConnection.scanFile` to be able to index that file into `MediaStore`

#### Media content
If your app works with media files that provide value to the user only within your app, it's best to store them in app-specific directories within external storage
```
@Nullable
File getAppSpecificAlbumStorageDir(Context context, String albumName) {
    // Get the pictures directory that's inside the app-specific directory on
    // external storage.
    File file = new File(context.getExternalFilesDir(
            Environment.DIRECTORY_PICTURES), albumName);
    if (file == null || !file.mkdirs()) {
        Log.e(LOG_TAG, "Directory not created");
    }
    return file;
}
```

It's important that you use directory names provided by API constants like DIRECTORY_PICTURES. These directory names ensure that the files are treated properly by the system. If none of the pre-defined sub-directory names suit your files, you can instead pass null into getExternalFilesDir(). This returns the root app-specific directory within external storage.


## Query Free Space
```
// in this example the App needs 10 MB within internal storage.
private static final long NUM_BYTES_NEEDED_FOR_MY_APP = 1024 * 1024 * 10L;

StorageManager storageManager =
        getApplicationContext().getSystemService(StorageManager.class);
UUID appSpecificInternalDirUuid = storageManager.getUuidForPath(getFilesDir());
long availableBytes =
        storageManager.getAllocatableBytes(appSpecificInternalDirUuid);
if (availableBytes >= NUM_BYTES_NEEDED_FOR_MY_APP) {
    storageManager.allocateBytes(
            appSpecificInternalDirUuid, NUM_BYTES_NEEDED_FOR_MY_APP);
} else {
    // this means the storage space availalbe in the user's device is not enough
    // so we give the option to free space by clearing cache or removing files from its local unit

    // To request that the user remove all app cache files instead, set
    // "action" to ACTION_CLEAR_APP_CACHE.
    Intent storageIntent = new Intent();
    storageIntent.setAction(ACTION_MANAGE_STORAGE);

    // You can also calculate devices available space with
    // StorageStatsManager.getFreeBytes() / StorageStatsManager.getTotalBytes()
}
```

You can write the file right away(without checking available space), then catch an IOException if one occurs. You may need to do this if you don't know exactly how much space you need, like when changing an image from PNG to JPG before storing it

### Create a storage management activity
You can declare a custom "manage space" activity using the `android:manageSpaceActivity` attribute in the manifest file. File manager apps can invoke this activity even when your app doesn't export the activity; that is, when your activity sets `android:exported` to false.

## Shared Storage(The opposite of app-specific storage)
Android provides APIs for storing and accessing the following types of shareable data:

* **Media content**: The system provides standard public directories for these kinds of files, so the user has a common location for all their photos, another common location for all their music and audio files, and so on. Your app can access this content using the platform's `MediaStore API`.
* **Documents and other files**: The system has a special directory for containing other file types, such as PDF documents and books that use the EPUB format. Your app can access these files using the platform's Storage Access Framework. If your app wants to access a file within the MediaStore.Downloads collection that your app didn't create, you must use that Storage Access Framework
* [Datasets](https://developer.android.com/training/data-storage/shared/datasets): On Android 11 (API level 30) and higher, the system caches large datasets that multiple apps might use. These datasets can support use cases like machine learning and media playback. Apps can access these shared datasets using the `BlobStoreManager` API.

### Media
App attribution of media files
When scoped storage is enabled for an app that targets Android 10 or higher, the system attributes an app to each media file, which determines the files that your app can access when it hasn't requested any storage permissions. Each file can be attributed to only one app. Therefore, if your app creates a media file that's stored in the photos, videos, or audio files media collection, your app has access to the file.

If the user uninstalls and reinstalls your app, however, you must request READ_EXTERNAL_STORAGE to access the files that your app originally created. This permission request is required because the system considers the file to be attributed to the previously installed version of the app, rather than the newly installed one.

If your app works with media files that provide value to the user only within your app, it's best to store them in app-specific directories within external storage.

### Storage volumes
Apps that target Android 10 or higher can access the unique name that the system assigns to each external storage volume. This naming system helps you efficiently organize and index content, and it gives you control over where new media files are stored.

The following volumes are particularly useful to keep in mind:

* **VOLUME_EXTERNAL** volume provides a view of all shared storage volumes on the device. You can read the contents of this synthetic volume, but you cannot modify the contents.
* **VOLUME_EXTERNAL_PRIMARY** volume represents the primary shared storage volume on the device. You can read and modify the contents of this volume.

### [Location where media was captured](https://developer.android.com/training/data-storage/shared/media#location-media-captured)
Some photographs and videos contain location information in their metadata, which shows the place where a photograph was taken or where a video was recorded.

How you access this location information in your app depends on whether you need to access location information for a photograph or for a video.

### [Update in native code](https://developer.android.com/training/data-storage/shared/media#update-native-code)
If you need to write media files using native libraries, pass the file's associated file descriptor from your Java-based or Kotlin-based code into your native code.

### Photo Picker
The photo picker is available on devices that meet the following criteria:

* Run Android 11 (API level 30) or higher
* Receive changes to Modular System Components through Google System Updates

Older devices that run Android 4.4 (API level 19) through Android 10 (API level 29) and Android Go devices running Android 11 or 12 that support Google Play services 
can install a backported version of the photo picker. To enable the automatic installation of the backported photo picker module through Google Play services, add the 
following entry to the <application> tag in your app's manifest file:

```
<!-- Trigger Google Play services to install the backported photo picker module. -->
<service android:name="com.google.android.gms.metadata.ModuleDependencies"
         android:enabled="false"
         android:exported="false"
         tools:ignore="MissingClass">
    <intent-filter>
        <action android:name="com.google.android.gms.metadata.MODULE_DEPENDENCIES" />
    </intent-filter>
    <meta-data android:name="photopicker_activity:0:required" android:value="" />
</service>
```

Prior android 29 if your app can not install this picker then if you want to let user select the pictures then you need to implement your own UI and access the `READ_EXTERNAL_STORAGE`
permission, with that permission you actually get access to all external storage files so you might as well don't even ask the user to choose and instead use all of the files.

### Use cases that require an alternative to media store

#### Working with other types of files
If your app works with documents and files that don't exclusively contain media content, such as files that use the EPUB or PDF file extension, use the ACTION_OPEN_DOCUMENT intent action, as described in the guide to storing and accessing documents and other files.

#### File sharing in companion apps
In cases where you provide a suite of companion apps, such as a messaging app and a profile app, set up file sharing using content:// URIs. We also recommend this workflow as a security best practice

## Access documents and other files from shared storage(Storage Access Framework)
This is the "Storage Access Framework" we have mentioned a few times before in this document. On devices that run Android 4.4 (API level 19) and higher, your app can interact with a documents provider, including external storage volumes and cloud-based storage, using the Storage Access Framework. This framework allows users to interact with a system picker to choose a documents provider and select specific documents and other files for your app to create, open, or modify.

Because the user is involved in selecting the files or directories that your app can access, this mechanism doesn't require any system permissions, and user control and privacy is enhanced. Additionally, these files, which are stored outside of an app-specific directory and outside of the media store, remain on the device after your app is uninstalled.

Using the framework involves the following steps:

1. An app invokes an intent that contains a storage-related action. This action corresponds to a specific use case that the framework makes available.
2. The user sees a system picker, allowing them to browse a documents provider and choose a location or document where the storage-related action takes place.
3. The app gains read and write access to a URI that represents the user's chosen location or document. Using this URI, the app can perform operations on the chosen location.

### Use cases for accessing documents and other files
The Storage Access Framework supports the following use cases for accessing files and other documents.

* Create a new file: The ACTION_CREATE_DOCUMENT intent action allows users to save a file in a specific location.
* Open a document or file: The ACTION_OPEN_DOCUMENT intent action allows users to select a specific document or file to open.
* Grant access to a directory's contents: The ACTION_OPEN_DOCUMENT_TREE intent action, available on Android 5.0 (API level 21) and higher, allows users to select a specific directory, granting your app access to all of the files and sub-directories within that directory.

## [Send simple data to other apps](https://developer.android.com/training/sharing/send)
Android uses intents and their associated extras to let users share information quickly and easily using their favorite apps.

Android provides two ways for users to share data between apps:

The Android Sharesheet is primarily designed for sending content outside your app and/or directly to another user. For example, sharing a URL with a friend.
The Android intent resolver is best suited for passing data to the next stage of a well-defined task. For example, opening a PDF from your app and letting users pick their preferred viewer.

## [Receive simple data from other apps](https://developer.android.com/training/sharing/receive)
Users of other apps frequently send data to your app through the Android Sharesheet or the intent resolver. Apps that send data to your app must set a MIME type for that data. Your app can receive data sent by another app in the following ways:

* An Activity with a matching intent-filter tag in the manifest
* [Sharing Shortcuts/Share Targets](https://developer.android.com/training/sharing/direct-share-targets) published by your app.
  
Direct Share targets are deep links into a specific Activity within your app. They often represent a person or a group, and the Android Sharesheet shows them. For example, a messaging app can provide a Direct Share target for a person that deep links directly into a conversation with that person. See Provide Direct Share targets for detailed instructions.

## [Sharing files](https://developer.android.com/training/secure-file-sharing)
Apps often have a need to offer one or more of their files to another app. For example, an image gallery may want to offer files to image editors, or a file management app may want to allow users to copy and paste files between areas in external storage. One way a sending app can share a file is to respond to a request from the receiving app.

You can securely share files from your app to another app using content URIs generated by the Android FileProvider component and temporary permissions that you grant to the receiving app for the content URI.

## [Printing FIles](https://developer.android.com/training/printing)
Android users frequently view content solely on their devices, but there are times when showing someone a screen is not an adequate way to share information. Being able to print information from your Android application gives users a way to see a larger version of the content from your app or share it with another person who is not using your application. Printing also allows them to create a snapshot of information that does not depend on having a device, sufficient battery power, or a wireless network connection.

In Android 4.4 (API level 19) and higher, the framework provides services for printing images and documents directly from Android applications. You can enable printing in your application, including printing images, HTML pages and creating custom documents for printing.

## Content Providers
Help an application manage access to data stored by itself or stored by other apps and provide a way to share data with other apps. They encapsulate the data and provide mechanisms for defining data security. Content providers are the standard interface that connects data in one process with code running in another process. you can configure a content provider to let other applications securely access and modify your app data. They provide an abstraction that lets you make modifications to your application data storage implementation without affecting other applications that rely on access to your data. They often provides its own UI for working with the data. They are primarily used by other applications, which access the provider using a provider client object. Together, providers and provider clients offer a consistent, standard interface to data that also handles interprocess communication and secure data access. Typically you use them in either of the following two ways, to access an existing content provider in another application or creating a new content provider in your application to share data with other applications.

A number of other classes rely on the ContentProvider class:

* AbstractThreadedSyncAdapter
* CursorAdapter
* CursorLoader: this one was implemented using the [Loaders](https://developer.android.com/guide/components/loaders) but it seems that after android 9/API level 28 they where deprecated

Some use cases of content providers are:
* To implement custom search suggestions in your application.
* To expose your application data to widgets/Sending data to a widget
* To copy and paste complex data or files from your application to other applications.
* Sharing access to your application data with other applications
* Returning custom search suggestions for your application through the search framework using `SearchRecentSuggestionsProvider`
* Synchronizing application data with your server using an implementation of `AbstractThreadedSyncAdapter`

The Android framework includes content providers that manage data such as audio, video, images, and personal contact information. You can see some of them listed in the reference documentation for the android.provider package.

A content provider can be used to manage access to a variety of data storage sources, including both structured data, such as a SQLite relational database, or unstructured data such as image files.

If you are using a content provider for sharing data between only your own apps, we recommend using the android:protectionLevel attribute set to signature protection. Signature permissions don't require user confirmation, so they provide a better user experience and more controlled access to the content provider data when the apps accessing the data are signed with the same key. You can also set more granular access by declaring the android:grantUriPermissions attribute and using the FLAG_GRANT_READ_URI_PERMISSION and FLAG_GRANT_WRITE_URI_PERMISSION flags in the Intent object that activates the component. The scope of these permissions can be further limited by the <grant-uri-permission> element.

## Example(Content Provider)
Use `ContentResolver` object in your application's Context to communicate with the provider as a client. A provider object(class implementing `ContentProvider`) receives data requests from clients, performs the requested action, and returns the results. This object has methods that call identically named methods in the provider object, an instance of one of the concrete subclasses of ContentProvider. The ContentResolver methods provide the basic "CRUD" (create, retrieve, update, and delete) functions of persistent storage.

To access a provider, your application usually has to request specific permissions in its manifest file.

I will not give a detail example but will describe the actions needed to implement one.

As mentioned we need a provider that acts similar to a server in the sense that clients(ContentResolvers) communicate with them and also usually the clients will be other apps. Content providers are basically an interface the clients use to save, read and modify data, to do this you can store info in any way you want but usually that may be a relational local database or files on the side of the content provided(server), a local DB would be preffered if you need complex objects, and for files like picture, documents, you store and retrieve them as files usually from your private scoped local storage. However the content provider interface is similar to querying from a database and when you implement it you'll override methods for querying, insert, delete, update and when a client interacts with the provider it will be returned a `Cursor` object when reading which will let you iterate over the matches found from perfoming the query.

You will also need to define the provider's authority string, content URIs, and column names(or file names). If you want the provider's application to handle intents, also define intent actions, extras data, and flags. Also define the permissions that you require for applications that want to access your data. Consider defining all these values as constants in a separate contract class. Later, you can expose this class to other developer.

# Services
Services can also be protected using the `android:permission` attribute. By doing so, other applications need to declare a corresponding `<uses-permission>` element in their own manifest to be able to start, stop, or bind to the service. You can get the same behavior at rutning with the function `checkCallingPermission()` before executing the implementation of the call, however, it's recommend using the declarative permissions in the manifest, since those are less prone to oversight.

# Security

## [Play Integrity API](https://developer.android.com/google/play/integrity/overview)
helps you check that user actions and server requests are coming from your genuine app, installed by Google Play, running on a genuine and certified Android device. 

# Interprocess Communication
Some apps attempt to implement IPC using traditional Linux techniques such as network sockets and shared files. However, we recommend instead that you use Android system functionality for IPC such as Intent, Binder or Messenger with a Service, and BroadcastReceiver.

## Binder and Messenger interfaces(taken from "security checklist")
Using Binder or Messenger is the preferred mechanism for RPC style IPC on Android. They provide well-defined interfaces that enable mutual authentication of the endpoints, if required.

We recommend that you design your app interfaces in a way that doesn't require interface-specific permission checks. Binder and Messenger objects aren't declared within the application manifest, and therefore you can't apply declarative permissions directly to them. They generally inherit permissions declared in the application manifest for the Service or Activity within which they are implemented. If you are creating an interface that requires authentication and/or access controls, you must explicitly add those controls as code in the Binder or Messenger interface.

# Extras

## Sync adapter framework/AbstractThreadedSyncAdapter
Is designed to facilitate the synchronization of data between a device and a remote server. It allows apps to manage data updates seamlessly, ensuring that users have access to the most current information without manual intervention. This framework is particularly useful for applications that require regular updates from a server, such as email clients, social media apps, and news aggregators.

Be aware one of their requirements would be to implement a content provider, but in case you're already storing local data in another form you can [create a stub content provider](https://developer.android.com/training/sync-adapters/creating-stub-provider).

## Security in a virtual machine
Dalvik is Android's runtime virtual machine (VM). 

there are two broad issues that might be different about writing apps for Android:

* Some virtual machines, such as the JVM or .NET runtime, act as a security boundary, isolating code from the underlying operating system capabilities. On Android, the Dalvik VM is not a security boundary—the application sandbox is implemented at the OS level, so Dalvik can interoperate with native code in the same application without any security constraints.


* Given the limited storage on mobile devices, it's common for developers to want to build modular applications and use dynamic class loading. When doing this, consider both the source where you retrieve your application logic and where you store it locally. Don't use dynamic class loading from sources that aren't verified, such as unsecured network sources or external storage, because that code might be modified to include malicious behavior.

## Things That Can Not Change
manifest package name is the certificate that application is signed with. The signing certificate represents the author of the application. If you change the certificate an application is signed with, it is now a different application because it comes from a different author. This different application can’t be uploaded to Market as an update to the original application, nor can it be installed onto a device as an update. Info taken from [Dianne's Hackborn article](https://android-developers.googleblog.com/2011/06/things-that-cannot-change.html)

Dynamic vs Static Broadcast Receivers


