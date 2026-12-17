# デザイナーコードを他プロジェクトへ移行する

.NET 6 のプロジェクトでデザイナーが使えないコントロールを、.NET Framework のプロジェクトでデザインし、Form のファイルを .NET 6 のプロジェクトへ移すサンプルです。
UltraToolbarsManager を例に、.NET Framework 側の `Form1.cs`、`Form1.Designer.cs`、`Form1.resx` を .NET 6 側へコピーして、名前空間を合わせています。

詳しい解説は、KB 記事「[デザイナーコードを他プロジェクトへ移行する](https://kb.jp.infragistics.com/?p=8981)」を参照してください。

## ポイント

- [netframeworkAppForDesign](netframeworkAppForDesign/netframeworkAppForDesign/Form1.Designer.cs): デザイン用の .NET Framework のプロジェクトです。UltraToolbarsManager と、FileNew ボタンを配置しています。
- [net6-app](net6-app/net6-app/Form1.Designer.cs): 上のフォーム定義を、名前空間を `net6_app` に直して取り込んだ .NET 6 のプロジェクトです。

## 実行方法

それぞれのフォルダーのソリューション (`netframeworkAppForDesign/netframeworkAppForDesign.sln`、`net6-app/net6-app.sln`) を、Visual Studio で開いて実行してください。
`netframeworkAppForDesign` は .NET Framework 4.8 で、Infragistics Windows Forms の 21.2 (`Infragistics4.*.v21.2`) を参照します。
`net6-app` は net6.0-windows で、NuGet パッケージ `Infragistics.WinForms.Toolbars` 21.2.104 を使います。パッケージの復元には、Infragistics の NuGet フィードが必要です。`dotnet build` でビルドできることを確認しています。
`netframeworkAppForDesign` は、作成時点の版のまま保存しています。Infragistics 製品のライセンスと、該当バージョンのアセンブリが必要です。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
