# Slackレポート自動化フロー（n8n）

## 💡 概要
Google Sheets で管理している商況管理シートを整形し、Slackに自動通知するn8nワークフロー。

## 🔧 使用コード（商況管理から取得）
```javascript
// 入力データを取得
const inputData = $input.all();
const firstItem = inputData[0];
// すべてのキーを取得
const keys = Object.keys(firstItem.json);
// row_number以外の最初のキーの値を取得
let content = "";
for (const key of keys) {
  if (key !== "row_number") {
    content = firstItem.json[key] || key;
    break;
  }
}
// Google DocsのIDが含まれている場合は削除
if (content.includes("パイプライン粗利合計: ¥")) {
  const lastIndex = content.lastIndexOf("パイプライン粗利合計: ¥");
  const endIndex = content.indexOf("\n", lastIndex + 30);
  if (endIndex > 0) {
    content = content.substring(0, endIndex);
  }
}
// 必要なデータを整形
const output = {
  title: "ビズフリ_全体サマリ",  // ← ここを変更
  date: new Date().toISOString(),
  content: content.trim(),
  formattedDate: new Date().toLocaleDateString('ja-JP')
};
return [output];
```javascript



    googleDocsContent: `エラーが発生しました:\n${error.message}\n\n処理時刻: ${new Date().toISOString()}`,
    エラー: true,
    メッセージ: error.message,
    処理時刻: new Date().toISOString()
  };
}
