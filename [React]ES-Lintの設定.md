## ESLint設定追加
### 追加Plugin
- eslint-plugin-simple-import-sort

### react/jsx-boolean-value

❌ 悪い例
```
<TestComponent isEnable={true} />
```
✔️  良い例
```
<TestComponent isEnable />
```

### react/jsx-curly-brace-presence

❌ 悪い例
```
<TestComponent title={"Test Title"} />
```
✔️  良い例
```
<TestComponent title="Test Title" />
```

### react/self-closing-comp

❌ 悪い例
```
<TestComponent></TestComponent>
<img ...></img>
```
✔️  良い例
```
<TestComponent />
<img />
```

## Prettier設定追加
### singleQuote: true
❌ 悪い例
```
const name = "hoge"
```
✔️  良い例
```
const name = 'hoge'
```

### semi: false
❌ 悪い例
```
const name = 'hoge';
```
✔️  良い例
```
const name = 'hoge'
```

### bracketSpacing: false
❌ 悪い例
```
const user = {name: 'hoge', age: 100}
```
✔️  良い例
```
const user = { name: 'hoge', age: 100 }
```

## VS Codeの設定
1. Prettierの拡張をインストール
2. ESLintの拡張をインストール
3. `settings.json` を開き下記を追記する
```
  "editor.formatOnSave": true,
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
```
手動でlint/formatを行いたい場合は `npm run lint` か `npm run format` で実行可能。

本PRで設定した項目のほとんどはVS Codeで保存時に自動的に修正される。

### その他
`package.json` から不要な設定を削除。`browserslist`