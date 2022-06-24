# やったこと

<!-- TOC depthFrom:2 depthTo:3 -->

- [1. 参考にしたサイト](#1-参考にしたサイト)
- [2. 準備](#2-準備)
    - [2.1. Node.jsのインストール](#21-nodejsのインストール)
    - [2.2. VS Code Extention Generator のインストール](#22-vs-code-extention-generator-のインストール)
- [3. Hello World](#3-hello-world)
- [4. エディタを操作するサンプル](#4-エディタを操作するサンプル)

<!-- /TOC -->

## 1. 参考にしたサイト

https://qiita.com/dfurusaka/items/dabd0941abb4183f7b42

---

## 2. 準備

### 2.1. Node.jsのインストール

- 12.8.2 LTS 64bit版をインストール
- インストールパス : C:\Program Files\nodejs\
- 設定はデフォルトのまま

### 2.2. VS Code Extention Generator のインストール

1. コマンドプロンプトを開いて以下のコマンド

```cmd
(...)> npm install -g yo generator-code
```

---

## 3. Hello World

以下のサイトを参考に Hello World をやってみる
https://code.visualstudio.com/api/get-started/your-first-extension

1. 空の作業フォルダを作成
1. 作業フォルダでコマンドプロンプトを開いて以下のコマンド

```cmd
(作業フォルダ)> yo code
```

1. 以下を選択

```cmd
? What type of extension do you want to create? New Extension (TypeScript)
? What's the name of your extension? HelloWorld
? What's the identifier of your extension? helloworld
? What's the description of your extension?
? Initialize a git repository? Yes
? Which package manager to use? npm
```

1. 以下、最初に記載の参考ページどおり

---

## 4. エディタを操作するサンプル

https://github.com/microsoft/vscode-extension-samples/tree/master/document-editing-sample
https://qiita.com/RAWSEQ/items/7c53596754d2a102499f
