拡張機能の各コマンドはキーにバインディングできるが、  
複数のコマンドが同じキーに割り当たっている場合、when句によって呼び出されるコマンドが決まる。

既存の when句では適当な条件付けができない場合は、独自に Context Key (=when句) を作成することができる。

```json
		"keybindings": [
			{
				"command": "myExtension.myCommand",
				"key": "tab",
				"when": "editorLangId == markdown && editorTextFocus"
			},
```

```typescript
if(status) {
    vscode.commands.executeCommand('setContext', 'myCusomContextKey', true);
}
else {
    vscode.commands.executeCommand('setContext', 'myCusomContextKey', true);
}
```

参考 : https://code.visualstudio.com/api/references/when-clause-contexts