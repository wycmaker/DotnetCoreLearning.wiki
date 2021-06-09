### 1. 建立專案 — 選擇Asp.net Core Web 應用程式

<img src="https://github.com/wycmaker/DotnetCoreLearning/blob/main/image/VisualStudio/introduction_1.png" alt="介紹圖片" width="800"/>

### 2. 選擇專案類型 — 因為前後端分離，所以這邊選擇的範本為Web API

<img src="https://github.com/wycmaker/DotnetCoreLearning/blob/main/image/VisualStudio/introduction_2.png" alt="介紹圖片" width="800"/>

### 3. 建立完後，會看到Asp.net Core的專案資料夾為下圖

<img src="https://github.com/wycmaker/DotnetCoreLearning/blob/main/image/VisualStudio/introduction_3.png" alt="介紹圖片" width="400"/>

>  launchSetting.json：設定專案啟動時的資訊，其中profiles中區分為兩個部分

    A. IISExpress：此物件是定義使用Visual Studio啟動專案時的設定

    B. Project：此物件是定義使用.Net CLI指定啟動專案時的設定

>  Controllers：此資料夾底下會放置所有的API Controller，寫成可以被別人呼叫的API

>  appsetting.json：與傳統.net framework專案中的Web.config有相同的作用，可以使用appsetting.{env}.json來切換不同的組態

>  Program.cs：程式的進入點，Main函式中定義啟動專案的設定

>  Startup.cs：Asp.net Core專案中最重要的檔案，在裡面可以定義所有需要用到的Service、請求的處理配置、資料庫連接方法(Entity Framework Core)等設定

    A. ConfigureServices：在這個Method下加入所有需要用到的套件、Service

    B. Configure：在這個Method下加入Http請求進入後的處理程序

基本上透過範本自動建立的上述檔案都可以不用做修改，可以直接執行，如果需要使用套件或Service會在後續的章節進行介紹。

### 4. Controller設置 — 與傳統.Net framework的ApiController不同，需特別注意

<img src="https://github.com/wycmaker/DotnetCoreLearning/blob/main/image/VisualStudio/introduction_4.png" alt="介紹圖片" width="400"/>

> .Net Core沒有ApiController類別，一律都是使用ControllerBase

> 如需使用ApiController，可在Controller上方加上[ApiController]

> .Net Core沒有WebApiConfig，所以API的路徑改用[Route("your route")]定義

> 原先使用的IhttpActionResult<T>須改為ActionResult<T>，return的用法與之前相同無須改變