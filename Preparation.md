Here's a quick start on how to use TinyLittleMvvm:

## 1. Preparation

### 1.1 Create a new WPF Application project

We need to start somewhere, don't we?

### 1.2 Delete the `MainWindow` class

We'll re-create the main window and its view model later.

Additionally, remove the `StartupUri` attribute from the `Application` element in `App.xaml`.

### 1.3 Add the *MahApps.Metro* NuGet package

    Install-Package MahApps.Metro

### 1.4 Add *MahApps.Metro* resources to your `app.xaml`

Just following [MahApps.Metro's quick start guide](http://mahapps.com/guides/quick-start.html) here:

> All of MahApp.Metro's resources are contained within separate resource dictionaries. In order for most of the controls to adopt the MahApps.Metro theme, you will need to add the following ResourceDictionaries to your `App.xaml`. 

```XML
<Application.Resources>
  <ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
      <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Controls.xaml" />
      <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Fonts.xaml" />
      <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Colors.xaml" />
      <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Accents/Blue.xaml" />
      <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Accents/BaseLight.xaml" />
    </ResourceDictionary.MergedDictionaries>
  </ResourceDictionary>
</Application.Resources>
```

## 2. Use TinyLittleMvvm

### 2.1 Add TinyLittleMvvm NuGet package

    Install-Package TinyLittleMvvm

### 2.2 Create your first view model

Add a folder `ViewModels` to your project. Add a class in this folder named `MainViewModel`, derive it from `PropertyChangedBase`.

```C#
public class MainViewModel : PropertyChangedBase {
}
```


### 2.3 Create the corresponding view 

Add a folder `Views` to your project. Add a WPF Window `MainView` to this folder, and immediately delete `MainView.xaml.cs` afterwards.

Since we're using `MahApps.Metro`, change the base class to `MetroWindow`. Your window's XAML should now look like this:

```XML
<Controls:MetroWindow x:Class="WpfApplication1.Views.MainView"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:Controls="http://metro.mahapps.com/winfx/xaml/controls"
        Title="MainView" Height="300" Width="300">
    <Grid>
        
    </Grid>
</Controls:MetroWindow>
```

### 2.4 Add the bootstrapper

Add a class `AppBootstrapper` inheriting `BootstrapperBase<MainViewModel>`. Override the `GetLogFolder()` method to return the folder where log files should be saved. I always implement it as follows:   

```C#
protected override string GetLogFolder() {
    var logFolder = Path.Combine(
        Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
        Assembly.GetEntryAssembly().GetName().Name,
        "Logs");

    if (!Directory.Exists(logFolder)) {
        Directory.CreateDirectory(logFolder);
    }

    return logFolder;
}
```

The next step is to register your view and your view model to the Autofac container. Just override the `ConfigureContainer()` method like this:

```C#
protected override void ConfigureContainer(ContainerBuilder builder) {
    base.ConfigureContainer(builder);

    builder.RegisterType<MainViewModel>();
    builder.RegisterType<MainView>();
}
```


And finally add your `AppBootstrapper` to your application resources in `App.xaml` as follows:  

```XML
<ResourceDictionary>
    <WpfApplication1:AppBootstrapper x:Key="bootstrapper" />
</ResourceDictionary>
```

Now you can start your application, your `MainView` will be displayed with it's `DataContext` set to `MainViewModel` instance.