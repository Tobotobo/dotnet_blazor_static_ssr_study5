# dotnet_blazor_static_ssr_study5

## 概要

* .NET Blazor の Static SSR をベースに、一部のコンポーネントのみ InteractiveWebAssembly を使用するサンプル

![alt text](docs/images/image.png)

## 詳細

```sh
dotnet new blazorwasm --empty --exclude-launch-settings --no-https -n DotnetStudy.Client
dotnet remove DotnetStudy.Client package Microsoft.AspNetCore.Components.WebAssembly.DevServer

dotnet new blazor --interactivity None --no-https -n DotnetStudy
dotnet add DotnetStudy package Microsoft.AspNetCore.Components.WebAssembly.Server
dotnet add DotnetStudy reference DotnetStudy.Client

```

### DotnetStudy.Client.csproj の変更 

`OverrideHtmlAssetPlaceholders` を削除し、`NoDefaultLaunchSettingsFile`, `StaticWebAssetProjectMode`, `BlazorDisableThrowNavigationException` の 3 つを追加する。

DotnetStudy.Client/DotnetStudy.Client.csproj
```xml
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>

    <!-- ↓ 削除 -->
    <OverrideHtmlAssetPlaceholders>true</OverrideHtmlAssetPlaceholders>

    <!-- ↓ 追加 -->
    <NoDefaultLaunchSettingsFile>true</NoDefaultLaunchSettingsFile>
    <StaticWebAssetProjectMode>Default</StaticWebAssetProjectMode>
    <BlazorDisableThrowNavigationException>true</BlazorDisableThrowNavigationException>
  </PropertyGroup>
```

### 以下を削除

* `DotnetStudy.Client/Layout`
* `DotnetStudy.Client/Pages`
* `DotnetStudy.Client/wwwroot`
* `DotnetStudy.Client/App.razor`


### Program.cs の変更

Program.cs の中身が以下だけになるように全部書き換え

DotnetStudy.Client/Program.cs
```cs
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;

var builder = WebAssemblyHostBuilder.CreateDefault(args);

await builder.Build().RunAsync();
```

### _Imports.razor の変更

以下の削除と追加を実施する。

DotnetStudy.Client/_Imports.razor
```cs
@using DotnetStudy.Client.Layout // 削除
@using static Microsoft.AspNetCore.Components.Web.RenderMode // 追加
```

### CounterIsland.razor を追加

DotnetStudy.Client/Components/CounterIsland.razor
```cs
@rendermode InteractiveWebAssembly

<button @onclick="Increment">
    Count: @count
</button>

@code {
    private int count;

    private void Increment()
    {
        count++;
    }
}
```


## `DotnetStudy/Program.cs` の変更

DotnetStudy/Program.cs
```cs
builder
    .Services.AddRazorComponents()
    .AddInteractiveWebAssemblyComponents(); // 追加
～～～～～～～～～～～～～～～～～～～～～～～～
app.MapRazorComponents<App>()
    .AddInteractiveWebAssemblyRenderMode() // 追加
    .AddAdditionalAssemblies(typeof(DotnetStudy.Client._Imports).Assembly); // 追加
```


DotnetStudy/Components/Pages/Counter.razor
```
@page "/counter"

<CounterIsland />
```

以下を追加

DotnetStudy/Components/_Imports.razor
```cs
@using DotnetStudy.Client.Components
```

DotnetStudy\Components\Layout\NavMenu.razor
```html
        <div class="nav-item px-3">
            <NavLink class="nav-link" href="counter">
                <span class="bi bi-list-nested-nav-menu" aria-hidden="true"></span> Counter
            </NavLink>
        </div>
```


```sh
dotnet run --project DotnetStudy
dotnet watch --project DotnetStudy
```