Answer is very simple.
This project uses [Fody](https://github.com/Fody/Fody) for weaving output assembly.

In every file which contains class members marked with [View], [MenuItem], [ViewEvent] will be generated method to resolve or bind members.

### Example
Before injecting
```csharp
[Activity(Label = "TestActivity")]
public class TestActivity : Activity
{
    [View] private Button _myButton { get; }

    protected override void OnCreate(Bundle savedInstanceState)
    {
        base.OnCreate(savedInstanceState);

        SetContentView(Resource.Layout.screen_test);

        Injector.InjectViews();

        _myButton.SetBackgroundColor(Color.AliceBlue);
    }
}
```

After injecting:
```csharp
[Activity(Label = "TestActivity")]
public class TestActivity : Activity
{
  [View] private Button _myButton { get; set; }

  protected virtual void OnCreate(Bundle savedInstanceState)
  {
    base.OnCreate(savedInstanceState);
    SetContentView(Resource.Layout.screen_test);
    Polkovnik_DroidInjector_InjectViews(Polkovnik_DroidInjector_GetRootView());
    _myButton.SetBackgroundColor(Color.AliceBlue);
  }

  private void Polkovnik_DroidInjector_InjectViews(View view)
  {
    Button viewById = (Button) view.FindViewById(Resource.Id.myButton);
    if (viewById == null)
        throw new InjectorException("Can't find view for Android.Widget.Button Polkovnik.DroidInjector.FodyClassLibrarySample.TestActivity::_myButton()");
    _myButton = viewById;
  }

  private View Polkovnik_DroidInjector_GetRootView()
  {
    return FindViewById(16908290);
  }
}
```

No magic, no reflection... 

### Injection speed ([detailed](https://github.com/MAX-POLKOVNIK/DroidInjector/wiki/View-injection-speed-benchmark)):

| Framework       | Injection time |
| --------------- |:-----------------:|
| DirectInjection | 7ms               |
| [DroidInjector](https://github.com/MAX-POLKOVNIK/DroidInjector)   | 10ms              |
| [Genetics](https://github.com/mattleibow/Genetics)         | 64ms              |
| [Cheeseknife](https://github.com/MarcelBraghetto/Cheeseknife)    | 60ms              |




