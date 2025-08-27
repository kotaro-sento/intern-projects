# Slackレポート自動化フロー（n8n）

## 💡 概要
Google Sheets で管理しているOKRシートを整形し、Slackに自動通知するn8nワークフロー。

## 🔧 使用コード（OKRから取得）
```javascript
// n8nでOKRデータを整形してレポートを生成するJavaScript

// データ取得
const input = $input.first().json;
let okrData = input && input.data ? input.data : [];

// データ存在チェック
if (!Array.isArray(okrData) || okrData.length === 0) {
  return [
    {
      json: {
        report: "⚠️ データが存在しませんでした。",
        timestamp: new Date().toISOString(),
        dataCount: 0,
        categoriesProcessed: 0
      }
    }
  ];
}

// 日付のフォーマット関数
function formatDate(dateStr) {
  const match = dateStr.match(/(\d{4})-(\d{2})-(\d{2})/);
  if (!match) return dateStr;
  
  const year = match[1];
  const month = match[2];
  const day = match[3];
  
  return `${year}-${month} ${day}週目`;
}

// 数値の表示形式変換関数
function formatNumber(value) {
  if (value === "" || value === null || value === undefined) return "";
  
  // パーセンテージの場合（0〜1の小数）
  if (typeof value === 'number' && value <= 1 && value > 0) {
    return `${(value * 100).toFixed(2)}%`;
  }
  
  // 大きな数値は3桁区切り
  if (typeof value === 'number' && value >= 1000) {
    return value.toLocaleString();
  }
  
  return value;
}

// カテゴリ設定
const categories = [
  "ビズリンク",
  "ビズフリ", 
  "ビズプロ",
  "ビズキャリ",
  "ビズウェル",
  "BPO",
  "開発部",
  "管理部",
  "経営管理部"
];

const categoryBoundaries = [0, 6, 12, 18, 24, 30, 36, 40, 46];

// レポート生成関数
function generateReport() {
  let report = "# FY26 上半期OKR レポート\n\n";
  
  for (let categoryIndex = 0; categoryIndex < categories.length; categoryIndex++) {
    const categoryName = categories[categoryIndex];
    const startBoundary = categoryBoundaries[categoryIndex];
    
    report += `## ${categoryName}\n\n`;
    
    // Objectiveを取得（境界+2のrow_number）
    const objectiveRecord = okrData.find(d => d.row_number === startBoundary + 2);
    if (objectiveRecord && objectiveRecord["FY26 上半期OKR"]) {
      report += `**Objective:** ${objectiveRecord["FY26 上半期OKR"]}\n\n`;
    }
    
    // Key Resultsを取得（Objective以降の4件）
    for (let i = 1; i <= 4; i++) {
      const krRecord = okrData.find(d => d.row_number === startBoundary + 2 + i);
      if (krRecord && krRecord["FY26 上半期OKR"]) {
        report += `### Key Result ${i}: ${krRecord["FY26 上半期OKR"]}\n\n`;
        
        // 定量データの表示
        const quantFields = ["数値目標", "実績値", "進捗率", "営業日進捗率"];
        quantFields.forEach(field => {
          if (krRecord[field] !== "" && krRecord[field] !== undefined && krRecord[field] !== null) {
            report += `- **${field}:** ${formatNumber(krRecord[field])}\n`;
          }
        });
        
        // 週次記録の取得と表示
        const weeklyEntries = [];
        Object.keys(krRecord).forEach(key => {
          if (key.match(/^\d{4}-\d{2}-\d{2}$/)) {
            const value = krRecord[key];
            if (value !== "" && value !== undefined && value !== null) {
              weeklyEntries.push({
                date: key,
                content: value
              });
            }
          }
        });
        
        if (weeklyEntries.length > 0) {
          report += "\n**週次記録:**\n";
          // 日付順にソート
          weeklyEntries.sort((a, b) => a.date.localeCompare(b.date));
          weeklyEntries.forEach(entry => {
            report += `- ${formatDate(entry.date)}: ${entry.content}\n`;
          });
        }
        
        report += "\n";
      }
    }
    
    report += "---\n\n";
  }
  
  return report;
}

// レポート生成実行
const report = generateReport();

// n8nの出力形式（配列＋jsonで返す）
return [
  {
    json: {
      report: report,
      timestamp: new Date().toISOString(),
      dataCount: okrData.length,
      categoriesProcessed: categories.length
    }
  }
];
