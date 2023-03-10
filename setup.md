# STEP1: access tokenの設定

access tokenを指定しなくても利用できますが、アクセス回数の制限が厳しいため、指定することをお勧めします。<br>
[手順](https://docs.github.com/ja/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#fine-grained-personal-access-token-%E3%81%AE%E4%BD%9C%E6%88%90) に沿ってaccess tokenを作成し、以下の20行目の値を変更してください。

https://github.com/LeoAndo/SwiftUIGithubSearch/blob/develop/SwiftUIGithubSearch/Data/API/Github/GithubService.swift#L20
```
before
var apiKey: String  { "" } 

after
var apiKey: String  { "YOUR TOKEN" } 
```
