アプリのアーキテクチャは以下のガイドラインを意識しています。<br>
https://developer.android.com/topic/architecture<br>

<img width="536" alt="スクリーンショット 2023-02-15 14 28 44" src="https://user-images.githubusercontent.com/16476224/218940816-4c492ccf-ea86-4afb-b284-2c8917a3cea6.png">

## 実装メモ

- ui layer
  - Previewでは画面の状態を網羅できるようにuiStateを引数に渡せるかたちのView設計を意識
    - https://github.com/LeoAndo/SwiftUIGithubSearch/blob/develop/SwiftUIGithubSearch/UI/Search/SearchScreen.swift#L114:L157
    - https://github.com/LeoAndo/SwiftUIGithubSearch/blob/develop/SwiftUIGithubSearch/UI/Detail/DetailScreen.swift#L70:L83
  - ViewModel では `@MainActor`を使用します 以下のエラーを回避するため
    ```
    Fix: [SwiftUI] Publishing changes from background threads is not allowed; make sure to publish values from the main thread (via operators like receive(on:)) on model updates.  
    ```
- data layer
  - アプリケーション固有のカスタマイズしたErrorを返す
    - https://github.com/LeoAndo/SwiftUIGithubSearch/blob/develop/SwiftUIGithubSearch/Data/API/Github/GithubApiHttpClient.swift
    - https://github.com/LeoAndo/SwiftUIGithubSearch/tree/develop/SwiftUIGithubSearch/Domain/Error

# Use Library

## Dependencies Injection
https://github.com/hmlongco/Factory<br>
