## 使い方

vscode.StatusBarItem を利用する。  
変数に確保して、 .text, .tooltip を設定し、.show(), .hide()で状態を変える。

```typescript
let myStatusBarItem: vscode.StatusBarItem;


export function activate(context: vscode.ExtensionContext) {
    // create a new status bar item that we can now manage
    myStatusBarItem = vscode.window.createStatusBarItem(
        vscode.StatusBarAlignment.Left,
        10000
    );
    context.subscriptions.push(myStatusBarItem);

    // register some listener that make sure the status bar
    // item always up-to-date
    context.subscriptions.push(
        vscode.window.onDidChangeActiveTextEditor(() => updateStatusBarItem(myStatusBarItem))
    );
    context.subscriptions.push(
        vscode.window.onDidChangeTextEditorSelection(() => updateStatusBarItem(myStatusBarItem))
    );
}

function updateStatusBarItem(statusBar :vscode.StatusBarItem) {
    if (inTable) {
        statusBar.text = `$(circle-large-filled) status is TRUE`;
        statusBar.tooltip = `status is TRUE`;
        statusBar.show();
    } else {
        statusBar.text = `$(circle-slash) status is FALSE`;
        statusBar.tooltip = `status is FALSE`;
        statusBar.show();
    }
}
```

参考 : https://vshaxe.github.io/vscode-extern/vscode/StatusBarItem.html


## ステータスバーに表示できるアイコン

.text にはアイコンを表示できる。  
`The text to show for the entry. You can embed icons in the text by leveraging the syntax:

My text $(icon-name) contains icons like $(icon-name) this one.`

使用できるアイコンは以下を参照。  
https://code.visualstudio.com/api/references/icons-in-labels