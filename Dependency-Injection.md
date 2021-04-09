[CaptchaN-DI-Microsoft-SvgUrl]: https://img.shields.io/nuget/v/CaptchaN.DI.Microsoft.svg
[CaptchaN-DI-Microsoft-NugetUrl]: https://www.nuget.org/packages/CaptchaN.DI.Microsoft

Now only the default container of .NET is supported. But it's not difficult to deal with others like Autofact, etc.. 

Contributions are welcomed.

## CaptchaN.DI.Microsoft

[![CaptchaN.DI.Microsoft][CaptchaN-DI-Microsoft-SvgUrl]][CaptchaN-DI-Microsoft-NugetUrl]

See the following codes in [ASP.NET Core Web API sample](https://github.com/LeaFrock/CaptchaN/tree/main/Samples/CaptchaN.WebApi),

```C#
    services.Configure<PainterOption>(Configuration.GetSection("CaptchaN"));
    services.AddCaptchaN()
        .UseFontRandomer(new DirectoryFontRandomerFactory() { FontDir = new(Path.Combine(HostEnvironment.ContentRootPath, "Fonts")) });
```

with the content among [appsettings.json](https://github.com/LeaFrock/CaptchaN/blob/main/Samples/CaptchaN.WebApi/appsettings.json).

* You may bind `PainterOption` with `appsettings.json`. Or you must create it before calling methods of `Painter`.
* You must call `UseFontRandomer` after `AddCaptchaN` because the library will not provide the concrete fonts and you have to load them by yourself. Since the library has provided `DirectoryFontRandomerFactory` for the most common scenarios, you can easily load the `*.ttf` font-files from the target directory into local memory.
* You may want to use your own implementations of `CaptchaN.Abstractions`, so just use the apis of `PainterBuilder` to replace the default ones.