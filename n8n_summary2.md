# Slackレポート自動化フロー（n8n）

## 💡 概要
Google Sheets で管理しているマーケシートを整形し、Slackに自動通知するn8nワークフロー。

## 🔧 使用コード（マーケシートから取得）
```javascript
// n8n マーケティングレポート整形スクリプト（Google Docs出力版）

// 媒体名とデータ範囲の定義
const mediaMapping = [
  { name: "Bizlink", startIndex: 21, endIndex: 41 },
  { name: "Bizlink（オーガニック）", startIndex: 42, endIndex: 62 },
  { name: "Bizlink（Gリスティング）", startIndex: 63, endIndex: 83 },
  { name: "Bizlink（紹介CP）", startIndex: 84, endIndex: 104 },
  { name: "Bizlink（Meta）", startIndex: 105, endIndex: 125 },
  { name: "Bizlink（X）", startIndex: 126, endIndex: 146 },
  { name: "Bizlink（リンクエッジ）", startIndex: 147, endIndex: 167 },
  { name: "フリーランススタート", startIndex: 168, endIndex: 188 },
  { name: "Indeed", startIndex: 189, endIndex: 209 },
  { name: "フリーランスHUB", startIndex: 210, endIndex: 230 },
  { name: "テックダイレクト", startIndex: 231, endIndex: 251 },
  { name: "Reworks", startIndex: 252, endIndex: 272 },
  { name: "Linkedin", startIndex: 273, endIndex: 293 },
  { name: "みん社保", startIndex: 294, endIndex: 314 },
  { name: "Type", startIndex: 315, endIndex: 335 },
  { name: "Freelanceboad", startIndex: 336, endIndex: 356 },
  { name: "キャリアインデックス", startIndex: 357, endIndex: 377 },
  { name: "エンスタ", startIndex: 378, endIndex: 398 },
  { name: "その他", startIndex: 399, endIndex: 419 }
];

// データ項目の定義（n番目からの相対位置）
const dataItems = [
  { name: "流入", offset: 6 },
  { name: "新規", offset: 7 },
  { name: "既存", offset: 8 },
  { name: "TG", offset: 9 },
  { name: "新規TG", offset: 10 },
  { name: "既存TG", offset: 11 },
  { name: "TG率", offset: 12, multiply100: true },
  { name: "カウ実施", offset: 13 },
  { name: "新規カウ", offset: 14 },
  { name: "既存カウ", offset: 15 },
  { name: "カウ実施率", offset: 16, multiply100: true },
  { name: "CPA", offset: 17 },
  { name: "CPA（TG）", offset: 18 },
  { name: "CAC", offset: 19 },
  { name: "総コスト", offset: 20 },
  { name: "決定数", offset: 21 },
  { name: "新規決定", offset: 22 },
  { name: "既存決定", offset: 23 },
  { name: "LTV", offset: 24 },
  { name: "ROI", offset: 25 },
  { name: "ユニットエコノミクス", offset: 26 }
];

// 日付キーの生成関数
function generateDateKeys() {
  const dateKeys = [];
  const months = [4, 5, 6, 7]; // 4月から7月まで（必要に応じて拡張）
  
  months.forEach(month => {
    for (let week = 1; week <= 5; week++) {
      dateKeys.push(`2025-${month.toString().padStart(2, '0')}-${week.toString().padStart(2, '0')}`);
    }
  });
  
  return dateKeys;
}

// 月次合計キーの生成関数
function generateMonthlyKeys() {
  const monthlyKeys = [];
  const months = [4, 5, 6, 7]; // 4月から7月まで
  
  months.forEach(month => {
    monthlyKeys.push(`2025-${month.toString().padStart(2, '0')}合計`);
  });
  
  return monthlyKeys;
}

// データ変換処理
function formatMarketingData(inputData) {
  try {
    if (!inputData) {
      throw new Error("入力データがnullまたはundefinedです");
    }
    
    // データの構造を適切に取得
    let data;
    if (Array.isArray(inputData)) {
      data = inputData;
    } else if (inputData.data && Array.isArray(inputData.data)) {
      data = inputData.data;
    } else if (Array.isArray(inputData[0]?.data)) {
      data = inputData[0].data;
    } else {
      throw new Error("データ構造が予期した形式ではありません");
    }
    
    const dateKeys = generateDateKeys();
    const monthlyKeys = generateMonthlyKeys();
    const result = [];
    
    // 各媒体のデータを処理
    mediaMapping.forEach(media => {
      const mediaData = {
        媒体名: media.name,
        データ: {}
      };
      
      // 各データ項目を処理
      dataItems.forEach(item => {
        const dataIndex = media.startIndex + item.offset - 1; // 配列は0スタートなので-1
        
        if (dataIndex < data.length && dataIndex >= 0) {
          const rowData = data[dataIndex];
          const itemData = {
            項目名: item.name,
            週次データ: {},
            月次データ: {}
          };
          
          // 各週のデータを取得
          dateKeys.forEach((dateKey) => {
            if (rowData && rowData[dateKey] !== undefined && rowData[dateKey] !== "") {
              let value = rowData[dateKey];
              
              // 数値の場合の処理
              if (typeof value === 'number') {
                // TG率とカウ実施率は100を掛ける（週次データのみ）
                if (item.multiply100) {
                  value = value * 100;
                }
                // 小数点以下2桁で四捨五入
                value = Math.round(value * 100) / 100;
              }
              
              itemData.週次データ[dateKey] = value;
            }
          });
          
          // 各月の合計データを取得（事前計算された値を使用）
          monthlyKeys.forEach((monthlyKey) => {
            if (rowData && rowData[monthlyKey] !== undefined && rowData[monthlyKey] !== "") {
              let value = rowData[monthlyKey];
              
              // 数値の場合の処理
              if (typeof value === 'number') {
                // 小数点以下2桁で四捨五入
                value = Math.round(value * 100) / 100;
              }
              
              itemData.月次データ[monthlyKey] = value;
            }
          });
          
          // データ項目をメディアデータに追加
          mediaData.データ[item.name] = itemData;
        }
      });
      
      result.push(mediaData);
    });
    
    return result;
    
  } catch (error) {
    console.error("データ変換エラー:", error);
    return [];
  }
}

// 月次サマリーを作成する関数（事前計算された合計値を使用）
function createMonthlySummary(formattedData) {
  if (!Array.isArray(formattedData)) {
    return {};
  }
  
  const summary = {};
  
  formattedData.forEach(media => {
    summary[media.媒体名] = {};
    
    // 各項目の月次データをそのまま使用
    Object.keys(media.データ).forEach(itemName => {
      const monthlyData = media.データ[itemName].月次データ;
      summary[media.媒体名][itemName] = monthlyData;
    });
  });
  
  return summary;
}

// データを文字列形式に変換する関数
function convertToFormattedText(formattedData, monthlySummary) {
  let output = "";
  
  // ヘッダー情報
  output += "=== マーケティングレポート整形結果 ===\n";
  output += `処理時刻: ${new Date().toISOString()}\n`;
  output += `処理対象媒体数: ${mediaMapping.length}\n`;
  output += `データ項目数: ${dataItems.length}\n`;
  output += `処理成功: ${Array.isArray(formattedData) && formattedData.length > 0}\n\n`;
  
  // 週次データの詳細
  output += "=== 週次データ詳細 ===\n\n";
  
  if (Array.isArray(formattedData) && formattedData.length > 0) {
    formattedData.forEach(media => {
      output += `【媒体名: ${media.媒体名}】\n`;
      output += "----------------------------------------------\n";
      
      Object.keys(media.データ).forEach(itemName => {
        const itemData = media.データ[itemName];
        output += `項目: ${itemName}\n`;
        
        const weeklyData = itemData.週次データ;
        Object.keys(weeklyData).forEach(dateKey => {
          // 日付キーを週次表示に変換 (2025-04-01 → 2025-04 1週目)
          const parts = dateKey.split('-');
          let displayKey = dateKey;
          if (parts.length === 3) {
            const year = parts[0];
            const month = parts[1];
            const week = parseInt(parts[2]);
            displayKey = `${year}-${month} ${week}週目`;
          }
          
          // 値の装飾
          let displayValue = weeklyData[dateKey];
          if (typeof displayValue === 'number') {
            // 金額項目の場合
            if (['CPA', 'CPA（TG）', 'CAC', '総コスト', 'LTV'].includes(itemName)) {
              displayValue = '¥' + displayValue.toLocaleString();
            }
            // パーセント項目の場合（週次データは既に100倍されているのでそのまま）
            else if (['TG率', 'カウ実施率', 'ROI'].includes(itemName)) {
              displayValue = displayValue.toFixed(2) + '%';
            }
          }
          
          output += `  ${displayKey}: ${displayValue}\n`;
        });
        
        // 月次データも表示
        const monthlyData = itemData.月次データ;
        if (Object.keys(monthlyData).length > 0) {
          output += `  月次合計:\n`;
          Object.keys(monthlyData).forEach(monthKey => {
            // 月次データの値も装飾
            let displayValue = monthlyData[monthKey];
            if (typeof displayValue === 'number') {
              // 金額項目の場合
              if (['CPA', 'CPA（TG）', 'CAC', '総コスト', 'LTV'].includes(itemName)) {
                displayValue = '¥' + displayValue.toLocaleString();
              }
              // パーセント項目の場合（月次データは事前計算済みなので100倍）
              else if (['TG率', 'カウ実施率', 'ROI'].includes(itemName)) {
                displayValue = (displayValue * 100).toFixed(2) + '%';
              }
            }
            output += `    ${monthKey}: ${displayValue}\n`;
          });
        }
        output += "\n";
      });
      
      output += "\n";
    });
  } else {
    output += "週次データの処理に失敗しました。\n\n";
  }
  
  // 月次サマリー
  output += "=== 月次サマリー ===\n\n";
  
  if (Object.keys(monthlySummary).length > 0) {
    Object.keys(monthlySummary).forEach(mediaName => {
      output += `【${mediaName}】\n`;
      output += "----------------------------------------------\n";
      
      Object.keys(monthlySummary[mediaName]).forEach(itemName => {
        output += `${itemName}:\n`;
        
        const monthlyData = monthlySummary[mediaName][itemName];
        Object.keys(monthlyData).forEach(month => {
          const value = Math.round(monthlyData[month] * 100) / 100;
          output += `  ${month}: ${value}\n`;
        });
        output += "\n";
      });
      
      output += "\n";
    });
  } else {
    output += "月次サマリーデータがありません。\n\n";
  }
  
  output += "=== 処理完了 ===\n";
  
  return output;
}

// メイン実行部分（n8nで使用）
try {
  // 入力データを取得
  const inputData = $input.first().json.data;
  
  // データを変換
  const formattedData = formatMarketingData(inputData);
  
  // 全てを1つの文字列にまとめる（月次サマリーは不要）
  const finalOutput = convertToFormattedText(formattedData, {});
  
  // Google Docs用に1つの文字列として返す
  return {
    googleDocsContent: finalOutput,
    処理時刻: new Date().toISOString(),
    データ処理成功: Array.isArray(formattedData) && formattedData.length > 0
  };
  
} catch (error) {
  console.error("メイン処理エラー:", error);
  return {
    googleDocsContent: `エラーが発生しました:\n${error.message}\n\n処理時刻: ${new Date().toISOString()}`,
    エラー: true,
    メッセージ: error.message,
    処理時刻: new Date().toISOString()
  };
}
