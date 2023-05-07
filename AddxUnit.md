# .NET MAUI (.NET7.0) に xUnitプロジェクトを追加

## 追加手順

### xUnitプロジェクトを追加

ソリューションを右クリックして、`追加` > `新しいプロジェクト`

![スクリーンショット 2023-05-07 10 34 04](https://user-images.githubusercontent.com/42940731/236653241-577bd8c7-2d31-4ffa-91e3-372834f38d8d.png)


`Webとコンソール` > `テスト` > `全般` > `xUnit テスト プロジェクト` を選択。

![スクリーンショット 2023-05-06 21 20 56](https://user-images.githubusercontent.com/42940731/236623676-d7ec9ac9-64ca-420d-ba0e-fa0db91be68f.png)


ターゲット　フレームワーク: `.NET 7.0`　を選択して `続行` 。

![スクリーンショット 2023-05-07 10 32 50](https://user-images.githubusercontent.com/42940731/236653220-8ef246d0-ff62-4c1f-b13f-55af8a88db83.png)

xUnitプロジェクトを追加。

![スクリーンショット 2023-05-06 21 19 58](https://user-images.githubusercontent.com/42940731/236623640-92043f65-2033-452c-a094-f5ca8a1f93dd.png)

### xUnitプロジェクトを連携するために .NET MAUI の .csproj を直接編集

```diff
diff --git a/ramenTimer/ramenTimer.csproj b/ramenTimer/ramenTimer.csproj
index 37799ca..9d926c6 100644
--- a/ramenTimer/ramenTimer.csproj
+++ b/ramenTimer/ramenTimer.csproj
@@ -1,11 +1,11 @@
 ﻿<Project Sdk="Microsoft.NET.Sdk">
 
        <PropertyGroup>
-               <TargetFrameworks>net7.0-android;net7.0-ios;net7.0-maccatalyst</TargetFrameworks>
+               <TargetFrameworks>net7.0-android;net7.0-ios;net7.0-maccatalyst;net7.0</TargetFrameworks>^M
                <TargetFrameworks Condition="$([MSBuild]::IsOSPlatform('windows'))">$(TargetFrameworks);net7.0-windows10.0.19041.0</TargetFrameworks>
                <!-- Uncomment to also build the tizen app. You will need to install tizen by following this: https://github.com/Samsung/Tizen.NET -->
                <!-- <TargetFrameworks>$(TargetFrameworks);net7.0-tizen</TargetFrameworks> -->
-               <OutputType>Exe</OutputType>
+               <OutputType Condition="'$(TargetFramework)' != 'net7.0'">Exe</OutputType>^M
                <RootNamespace>ramenTimer</RootNamespace>
                <UseMaui>true</UseMaui>
                <SingleProject>true</SingleProject>
```

編集が必要な理由は、上記手順でxUnitプロジェクトを追加しただけではxUnitプロジェクトから.NET MAUIプロジェクトを「プロジェクト参照」できないため。
対処方法は [Adding xUnit Test to your .NET MAUI Project](https://cedricgabrang.medium.com/adding-xunit-test-to-your-net-maui-project-ee36c00a8542) を参考にした。

### xUnitプロジェクトに .NET MAUI プロジェクトを「プロジェクト参照」として追加

![スクリーンショット 2023-05-06 22 42 55](https://user-images.githubusercontent.com/42940731/236627887-ce593168-79b1-4e85-9269-416d32b6807f.png)

プロジェクトタブで `ramenTimer` プロジェクトを選択

![スクリーンショット 2023-05-06 21 19 58](https://user-images.githubusercontent.com/42940731/236623640-92043f65-2033-452c-a094-f5ca8a1f93dd.png)

以上。これで xUnit プロジェクトから　.NET MAUI プロジェクトを参照することが可能となる。


## 参考

- [Adding xUnit Test to your .NET MAUI Project](https://cedricgabrang.medium.com/adding-xunit-test-to-your-net-maui-project-ee36c00a8542)
