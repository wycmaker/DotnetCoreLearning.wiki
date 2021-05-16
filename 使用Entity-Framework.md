# 使用Entity Framework Core

`Entity Framework Core`與傳統的`Entity Framework`不同，去除掉了原本的edmx的作法，所以Entity Framework算是從`.net framework`轉移到`.net core`較為複雜且需額外學習的地方。

## 安裝所需的套件

```
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
```

## 安裝.Net Cli所需的工具
```
dotnet tool install dotnet-ef -g
```

上述步驟都完成後，即可開始使用`Entity Framework`，官方的教學與網路上的教學基本上是以`Code first`的方式進行`Entity Framework`模型的建立，但大部分都會先規劃好資料庫才開始進行後端的開發，所以範例也將會使用`Database First`的方式進行模型的建立

## 建立模型

```
dotnet ef dbcontext scaffold [ConnectionString] [Provider] -o [OutputDir] -c [ContextName] -p [ProjectName]
```
* ConnectionString：填入資料庫的連線字串

* Provider：根據不同的資料庫填入不同的Provider，Sql server填入`Microsoft.EntityFrameworkCore.SqlServer`

* OutputDir：設定輸出的資料夾

* ContextName：設定模型的名稱

* ProjectName：設定模型要新增在哪個專案

還有一些其餘的參數可以設定，可以透過`dotnet ef dbcontext scaffold -h`查看其他的用法。

## 開始使用

```
// 在需要使用的地方宣告變數
private CalculatorContext _db;

// 使用時，用Using確保結束後自動釋放資源
using(_db = new CalculatorContext()) {
    // TODO
}
```

## 移動Connection String

1. 將連線字串移到launchSettings.json中

```
"environmentVariables": {
    "ASPNETCORE_ENVIRONMENT": "Development",
    "ConnectionString": "your connection string"
}
```

2. 修改Context的內容

```
// 原本的設定
optionsBuilder.UseSqlServer("Data Source=MSI\\SQLEXPRESS;Initial Catalog=Calculate;Integrated Security=True");

// 修改後的設定
optionsBuilder.UseSqlServer(Environment.GetEnvironmentVariable("ConnectionString"));
```

## 更新模型

```
dotnet ef dbcontext scaffold [ConnectionString] [Provider] -o [OutputDir] -c [ContextName] -p [ProjectName] -f -t [TableName]
```

基本上`entity framework core`當資料庫有更新，需要更新Context的方法與創建Context的指令相同，但需要加入`-f`來強制複寫，如果只需更新部分資料表可以使用`-t`來指令要更新的資料表
