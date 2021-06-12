# .Net Core介紹

Asp.net Core為跨平台開發的.Net架構，與.Net Framework不同，網站的部屬不僅限於IIS，在Apache、Nginx或其他Web Server上都可部屬，開發的操作都可以利用.Net Core CLI來完成，讓開發者可以用更輕量的開發工具，不用限.Net Framework需要使用Visual Studio才能便利的開發。

# .Net Core CLI常用指令

在使用之前需先安裝.Net Core SDK => [下載連結](https://dotnet.microsoft.com/download)

1. `dotnet --version`：用來檢查當前的.net core版本

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning> dotnet --version
3.1.404
```

2. `dotnet new -l`：查看新增的範本有哪些

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning> dotnet new -l
Templates                                         Short Name               Language          Tags
----------------------------------------------------------------------------------------------------------------------------------  
ASP.NET Core Empty                                web                      [C#], F#          Web/Empty
ASP.NET Core Web App (Model-View-Controller)      mvc                      [C#], F#          Web/MVC
ASP.NET Core Web App                              webapp                   [C#]              Web/MVC/Razor Pages
ASP.NET Core with Angular                         angular                  [C#]              Web/MVC/SPA
ASP.NET Core with React.js                        react                    [C#]              Web/MVC/SPA
ASP.NET Core with React.js and Redux              reactredux               [C#]              Web/MVC/SPA
ASP.NET Core Web API                              webapi                   [C#], F#          Web/WebAPI
dotnet gitignore file                             gitignore                                  Config
Solution File                                     sln                                        Solution
```

3. `dotnet new [Templates] -o [PathName]`：新增檔案或專案，如果`-o [PathName]`不加，則預設新增在當前的資料夾

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning> dotnet new webapi -o DotnetCoreLearning
The template "ASP.NET Core Web API" was created successfully.
Processing post-creation actions...
Running 'dotnet restore' on DotnetCoreLearning\DotnetCoreLearning.csproj...
  正在判斷要還原的專案...
  已還原 C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.csproj (107 ms 內)。

Restore succeeded.
```

4. `dotnet restore`：使用NuGet來還原專案的參考項目，在新增專案範本時會自動執行

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning> dotnet restore
  正在判斷要還原的專案...
  所有專案都在最新狀態，可進行還原。
```

5. `dotnet build`：用來建置專案

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning> dotnet build
Microsoft (R) Build Engine for .NET 16.7.1+52cd83677 版
Copyright (C) Microsoft Corporation. 著作權所有，並保留一切權利。

  正在判斷要還原的專案...
  所有專案都在最新狀態，可進行還原。
  DotnetCoreLearning -> C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\bin\Debug\netcoreapp3.1\DotnetCoreLearning.dll

建置成功。
    0 個警告
    0 個錯誤

經過時間 00:00:01.71
```

6. `dotnet run`：用來執行專案

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning> dotnet run
info: Microsoft.Hosting.Lifetime[0]
      Now listening on: https://localhost:5001
info: Microsoft.Hosting.Lifetime[0]
      Now listening on: http://localhost:5000
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Development
info: Microsoft.Hosting.Lifetime[0]
      Content root path: C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning
```

7. `dotnet add package [PackageName]`：安裝NuGet套件

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning> dotnet add package AutoMapper
  正在判斷要還原的專案...
  Writing C:\Users\sjkry505\AppData\Local\Temp\tmp1080.tmp
info : 正在將套件 'AutoMapper' 的 PackageReference 新增至專案 'C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.csproj'。
info : 正在還原 C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.csproj 的封裝...        
info :   GET https://api.nuget.org/v3-flatcontainer/automapper/index.json
info :   OK https://api.nuget.org/v3-flatcontainer/automapper/index.json 796 毫秒
info :   GET https://api.nuget.org/v3-flatcontainer/microsoft.csharp/index.json
info :   OK https://api.nuget.org/v3-flatcontainer/microsoft.csharp/index.json 742 毫秒
info :   GET https://api.nuget.org/v3-flatcontainer/microsoft.csharp/4.7.0/microsoft.csharp.4.7.0.nupkg
info :   OK https://api.nuget.org/v3-flatcontainer/microsoft.csharp/4.7.0/microsoft.csharp.4.7.0.nupkg 25 毫秒
info : 正在安裝 Microsoft.CSharp 4.7.0。
info : 正在安裝 System.Reflection.Emit 4.7.0。
info : 套件 'AutoMapper' 與專案 'C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.csproj' 中的所有架構相容。
info : 已將套件 'AutoMapper' 版本 '10.1.1' 的 PackageReference 新增至檔案 'C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.csproj'。
info : 正在認可還原...
info : 正在將資產檔案寫入磁碟。路徑: C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\obj\project.assets.json
log  : 已還原 C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.csproj (3.27 sec 內)。
```

8. `dot new sln`：新增解決方案，可以將多個專案放在同一個解決方案中進行管理

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning> dotnet new sln
The template "Solution File" was created successfully.
```

9. `dotnet new classlib -o [PathName] -f [DotNetStandard]`：新增類別庫，DotNetStandard可以自由選擇要新增的類別庫的.Net版本，預設為.Net Standard2.0

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning> dotnet new classlib -o DotnetCoreLearning.Mdl -f netcoreapp3.1   
The template "Class library" was created successfully.

Processing post-creation actions...
Running 'dotnet restore' on DotnetCoreLearning.Mdl\DotnetCoreLearning.Mdl.csproj...
  正在判斷要還原的專案...
  已還原 C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning.Mdl\DotnetCoreLearning.Mdl.csproj (95 ms 內)。

Restore succeeded.
```

10. `dotnet sln [SlnName] add [ProjectName]`：將專案加入至解決方案中

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning> dotnet sln DotnetCoreLearning.sln  add ./DotnetCoreLearning.Bll/DotnetCoreLearning.Bll.csproj
專案 `DotnetCoreLearning.Bll\DotnetCoreLearning.Bll.csproj` 已新增至解決方案。
```

> 要用命令列新增Controller的時候必須先安裝`dotnet-aspnet-codegenerator`，須注意版本相容性的問題，可透過`--version [Version]`來選擇要安裝的版本

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning> dotnet tool install -g dotnet-aspnet-codegenerator --version 3.1.4
您可以使用下列命令來叫用工具: dotnet-aspnet-codegenerator
已成功安裝工具 'dotnet-aspnet-codegenerator' ('3.1.4' 版)。
```

> 安裝完後，還須在專案中安裝`Microsoft.VisualStudio.Web.CodeGeneration.Design`套件，一樣須注意版本相容性的問題，可透過`-v [Version]`來選擇要安裝的版本

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning> dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design -v 3.1.4
  正在判斷要還原的專案...
  Writing C:\Users\sjkry505\AppData\Local\Temp\tmpC174.tmp
info : 正在將套件 'Microsoft.VisualStudio.Web.CodeGeneration.Design' 的 PackageReference 新增至專案 'C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.csproj'。
info : 正在還原 C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.csproj 的封裝...
info : 套件 'Microsoft.VisualStudio.Web.CodeGeneration.Design' 與專案 'C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCinfo : 已將套件 'Microsoft.VisualStudio.Web.CodeGeneration.Design' 版本 '3.1.4' 的 PackageReference 新增至檔案 'C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.csproj'。
info : 正在認可還原...
info : 正在將資產檔案寫入磁碟。路徑: C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning\obj\project.assets.json
log  : 已還原 C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.csproj 
(314 ms 內)。
```

> 都安裝完後，可以使用下列的指令進行Controller的安裝

11. `dotnet aspnet-codegenerator controller -name [ControllerName] -outDir [folderName]`：新增ApiController

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning> dotnet aspnet-codegenerator controller -name ApiController -outDir Controllers
Building project ...
Finding the generator 'controller'...
Running the generator 'controller'...
Added Controller : '\Controllers\ApiController.cs'.
RunTime 00:00:04.90
```

12. `dotnet add reference [projectName]`：加入參考，projectName為解決方案中的其他專案，或其他獨立的專案

```
PS C:\Users\sjkry505\Desktop\projects\DotnetCoreLearning\DotnetCoreLearning\DotnetCoreLearning.Dal> dotnet add reference ../DotnetCoreLearning.Mdl/DotnetCoreLearning.Mdl.csproj
參考 `..\DotnetCoreLearning.Mdl\DotnetCoreLearning.Mdl.csproj` 已新增至專案。
```

# 開發工具 — Visual Studio Code

如未安裝Visual Studio Code，請點此下載：[安裝Visual Studio Code](https://code.visualstudio.com/download)

## 推薦的擴充工具

1. C#：安裝後進行開發時，可以像用Visual Studio開發時一樣，有Intellisense，方便進行開發

2. C# Extension：安裝後可以直接新增類別或介面檔案，自動帶入namespace等資訊

3. C# XML Documentation Comments： 透過3個斜線可以自動產生註解，方便進行註解的撰寫

4. Auto-Using for C#：當使用到為引用的命名空間時，會自動產生Using命名空間，減少編譯時出現找不到命名空間的錯誤
