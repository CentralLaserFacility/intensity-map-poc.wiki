## Questions

Documentation for WriteableBitmap.PixelBuffer ??

OK to enable C# 9 with 'IsExternalInit' and <LangVersion> ??

Spurious intellisense errors in Visual Studio
  Happens consistently in Uno projects ...
  Also in 'ordinary' UWP and WPF projects ... XAML designer ???

After a source code change, and running the app again, 
sometimes changes haven't been applied ?

Image display, and Profiles
- All with UWP ?? : WriteableBitmap ; Canvas / Line etc
- All with Skia ??
- Mixture ?? eg WriteableBitmap for image, Skia for graphs ??

Skia support in WinUI ??
  Simple text project had version incompatibilities ...

Syncfusion UWP books in our Teams, or in our private GitHub ?

UWP end-of-life ???
https://nicksnettravels.builttoroam.com/net5-crossplatform/
- 'Microsoft hasn't confirmed this (and in much the same way that Silverlight was never discontinued, I doubt anyone will say this) but UWP as it stands today is effectively end-of-life. I doubt it will get NetStandard 2.1 or .NET 5 support.'

---------------------

Skeleton : 
- Dependency Injection
    Services configured in 'App.Loaded'
    Working with XUnit tests ; statics ??
- Writing 'log' messages
    System.Diagnostics.Debug 
    Scrolling window in the app ?
    Enabling categories of messages etc
- Handling uncaught exceptions
- Timer at the 'app' level ?
- Toolkit Messenger, or MediatR ?

-----------------------------

View Models structure

    Parent-Child nesting, with links back to parent

    DisplayPanel
      Source
        SourceSettings
        ProfileDisplaySettings
      ImagePresentationSettings
      UserPreferences

    Events ...

      New image acquired
      Setting changed
      Profile Display position changed

      Hmm - centralised dispatch, via a 'hub' ???
      Or maybe just rely on INotifyPropertyChanged ??

    Timer - created in 'App' ?? or per ViewModel ??

    Handling 'Loaded' and 'Unloaded' events ??

--------------------------

IDisplayPanelViewModel etc ... worth it ?
- Interfaces useful when initially thinking things through, but possibly little benefit now if we're building a tree of concrete classes ?
- Actually, good to keep them in (and also represent 'Parent' back links as Interfaces) because that will allow better tests, with Moq.

IIntensityMap etc
- Yes, still useful as we'll plug in improved implementations over time ...

--------------------------------------

Strange issues that have come up (19/Dec):
- The 'dynamic images' demo shows up timing glitches, relating to the amount of time it takes to replace the content of a WriteableBitmap PixelBuffer. Seems to vary between 3mS and as much as 150mS ; happens consistently when the update rate is about 30 fps, but often improves (!!??) when the update rate is made faster eg 50 fps. The doesn't seem to be related to GC, as memory usage is showing as constant. Will make a simplified standalone UWP app to demonstrate this.
- Aha, further investigation shows that (A) timer wakeups occur no faster than at 50mS intervals, even when the timer is set to trigger more frequently, (OK, this is Windows so it's a bt hopeful to expect a faster timeslice), and (B) when set to 50mS, the timer does indeed fire at regular 50mS intervals when the timer actions don't take much CPU. And (C) the time taken to load the PixelBuffer does indeed vary drastically. Best theory is that Windows notices that the app is taking a lot of CPU, and throttles the amount of time allocated to our thread ?? But, most of the time we're only taking 3-4mS to populate the buffer. Really weird.
- When the tree of directories in the Git Working Copy is copied to a different root directory, eg C:\tmp, the solution fails to build, because absolute paths are being used to specify some of the .csproj files.
- VS2019 (preview) freezes quite a lot, particularly when updating intellisense, when performing a Rename, or navigating to a Definition. Sometimes for 20 seconds. This doesn't happen in *any* other solutions, even ones with many more projects.
- The XAML designer shows unexpected syntax errors when importing a <UserControl>. However the project compiles and runs OK. After a few minutes of inactivity the squigglies sometimes go away. But then they come back ?? The initial spurious error seems to be 'the type UserControl does not support direct content'.
- For example, IntensityMapTestPage.xaml, 'The type UserControl does not support direct content', 28 errors ...

Minor quirks:
- When a branch is checked out, the 'Startup Project' has been set to ViewModels, which isn't useful.
- The Skia.Wpf project fails to build because 'Microsoft.Xaml.Interactivity' not found ; however installing 'Microsoft.Xaml.Behaviors.Wpf' (1.1.19) doesn't fix the problem, the reference is show with a yellow warning triangle (and come to that, how do you find out what that means??).
- VS2019 says ''Based on your solution, need to install extra components'. But the extra ones it would install don't seem relevant ??
- Toolbar in VS2019 indicates 'Ready' (at the left) even when another (animated) icon shows ongoing activity.

The project structure is pretty confusing - we can simplify it by removing the old original version () ??
