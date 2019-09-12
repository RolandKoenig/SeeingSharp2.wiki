# The bootstrapping process
Before using any rendering functionality from Seeing# you have to initialize it. Bootstrapping is available through the GraphicsCore.Loader class. Bootstrapping can only happen once. If you execute the process the second time, then you get an exception. The following code-snipped shows this for the base functionality of Seeing#. 

```csharp
GraphicsCore.Loader
    .Load();
```

The bootstrapping process is designed to be extensible in some ways. It is possible to include support for different UI frameworks as mentioned below. Also other functionality from different assemblies can be attached to the bootstrapping process by calling the appropriate method.

# Bootstrapping with WPF support
The best place for bootstrapping Seeing# in a WPF application is the App.xaml.cs file. Following code-snipped shows when to call the SupportWpf method. Don't forget to include the SeeingSharp.Wpf or SeeingSharp.WpfCore assembly and include the namespace SeeingSharp.Multimedia.Core.

```csharp
public partial class App : Application
{
    protected override void OnStartup(StartupEventArgs e)
    {
        GraphicsCore.Loader
            .SupportWpf()
            .Load();

        base.OnStartup(e);
    }
}
```

# Bootstrapping with Windows.Forms support
The best place for bootstrapping Seeing# in a Windows.Forms application is the Program.cs file. Following code-snipped shows when to call the SupportWinForms method. Don't forget to include the SeeingSharp.WinForms or SeeingSharp.WinFormsCore assembly and include the namespace SeeingSharp.Multimedia.Core.

```csharp
internal static class Program
{
    [STAThread]
    private static void Main()
    {
        GraphicsCore.Loader
            .SupportWinForms()
            .Load();

        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);
        Application.Run(new MainWindow());
    }
}
```

