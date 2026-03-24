# Week 5: 動態映射與颱風模擬分析

## 專案概述

本專案為 Week 5 的空間分析實作，專注於動態降雨資料獲取、即時地圖視覺化，以及颱風災害風險評估。專案整合了中央氣象署 API、地理空間分析和互動式網頁地圖，建立完整的災害預警系統。

### 主要功能
- 🌐 **即時降雨資料獲取**：從 CWA API 取得全台降雨測站資料
- 🗺️ **互動式地圖視覺化**：使用 Folium 建立動態降雨地圖
- 🌀 **颱風模擬分析**：重現颱風芬莞 (2025) 的災害情境
- 🏠 **避難所風險評估**：結合降雨與地形資料評估避難所安全性
- 📊 **空間分析**：緩衝區分析、空間連結、風險分級

## 專案架構

```
5_Class/
├── data/                    # 原始資料存放區
│   ├── terrain_risk_audit.json    # 避難所風險資料
│   └── scenarios/                  # 模擬情境資料
│       └── fungwong_202511.json    # 颱風芬莞模擬資料
├── outputs/                 # 分析結果輸出區
│   ├── rainfall_map_week5.html           # Lab 1 降雨地圖
│   └── typhoon_fungwong_risk_map.html   # Lab 2 颱風風險地圖
├── scripts/                # 分析腳本存放區
│   ├── Week5-Student.ipynb           # 主要分析筆記本
│   └── pre-lab.ipynb                 # 預實驗腳本
├── .env                    # 環境變數和 API Keys
├── .gitignore              # Git 忽略檔案規則
├── environment.yml         # Conda 環境配置檔案
└── README.md               # 專案說明文件
```

## 線上展示

### 🌐 互動式地圖
- **Lab 1 降雨地圖**：[https://samhu14.github.io/my-spatial-analysis-w1/outputs/rainfall_map_week5.html](https://samhu14.github.io/my-spatial-analysis-w1/outputs/rainfall_map_week5.html)
- **Lab 2 颱風風險地圖**：[https://samhu14.github.io/my-spatial-analysis-w1/outputs/typhoon_fungwong_risk_map.html](https://samhu14.github.io/my-spatial-analysis-w1/outputs/typhoon_fungwong_risk_map.html)

### 📋 地圖功能說明
- **降雨測站**：圓圈大小和顏色表示降雨強度
- **避難所標記**：按風險等級分色顯示（藍色=低風險、橙色=中風險、紅色=高風險、紫色=極高風險）
- **熱力圖**：顯示降雨空間分布
- **圖層控制**：可切換不同圖層顯示

## AI 診斷日誌

### 🔧 問題 1：避難所風險等級顏色顯示錯誤
**用戶提問**：
> "災資料顯示上好像有錯誤，例如原始JSON中'risk_level': '極高風險'，但在圖示上卻呈現綠色，並用綠色寫著'高風險'。這部分的問題應該是你沒有去看過JSON資料有什麼key。"

**AI 解決方案**：
```python
# 錯誤的原始程式碼
risk_colors = {
    'low': 'blue',
    'medium': 'orange', 
    'high': 'red'
}

# 修正後的程式碼
risk_colors = {
    '低風險': 'blue',      # 低風險 → 藍色
    '中風險': 'orange',    # 中風險 → 橙色  
    '高風險': 'red',       # 高風險 → 紅色
    '極高風險': 'purple'    # 極高風險 → 紫色
}
```

**學習重點**：實際資料處理時必須仔細檢查 JSON 結構，不能假設資料格式。

---

### 🔧 問題 2：坐標系統轉換錯誤
**用戶發現**：避難所坐標是 TWD97 (EPSG:3826) 但 Folium 需要 WGS84 (EPSG:4326)

**AI 解決方案**：
```python
# 轉換坐標系統到 WGS84（Folium 需要）
temp_gdf = gpd.GeoDataFrame(
    {'geometry': [geom]}, 
    crs=gdf_shelters.crs
).to_crs('EPSG:4326')

wgs84_geom = temp_gdf.geometry.iloc[0]
lat = wgs84_geom.y
lon = wgs84_geom.x
```

**學習重點**：空間分析中坐標系統一致性是最關鍵的基礎步驟。

---

### 🔧 問題 3：數值格式化錯誤
**錯誤訊息**：`ValueError: Unknown format code 'f' for object of type 'str'`

**AI 解決方案**：
```python
# 問題：經緯度資料是字串，無法使用數值格式化
# 解決：先轉換為數值型
gdf_rainfall['latitude'] = pd.to_numeric(gdf_rainfall['latitude'], errors='coerce')
gdf_rainfall['longitude'] = pd.to_numeric(gdf_rainfall['longitude'], errors='coerce')

# 移除無效的坐標資料
gdf_rainfall = gdf_rainfall.dropna(subset=['latitude', 'longitude'])
```

**學習重點**：資料清理是分析前的重要步驟，需要處理型別轉換和異常值。

---

### 🔧 問題 4：API SSL 憑證問題
**錯誤訊息**：`SSLError: HTTPSConnectionPool(host='opendata.cwa.gov.tw'...`

**AI 解決方案**：
```python
# 禁用 SSL 警告並跳過驗證
urllib3.disable_warnings(InsecureRequestWarning)
response = requests.get(url, verify=False, timeout=10)
```

**學習重點**：實際 API 整合時需要處理各種網路和安全問題。

---

### 🔧 問題 5：無資料值處理
**問題**：CWA 使用 -998 作為無資料標記

**AI 解決方案**：
```python
def get_precipitation(time_key):
    precip = rainfall_element.get(time_key, {}).get('Precipitation', 0)
    if precip == -998:
        return 0  # 過濾掉 -998 的無資料值
    return float(precip) if precip is not None else 0
```

**學習重點**：了解傳統系統的無資料編碼慣例，建立適當的處理邏輯。

## 環境設定

### Conda 環境

```bash
# 建立環境
conda env create -f environment.yml

# 啟動環境
conda activate 5_Class
```

### 必要套件

```python
# 核心套件
geopandas>=0.13.0
folium>=0.14.0
pandas>=1.5.0
requests>=2.28.0
python-dotenv>=0.19.0
```

## API Keys 設定

在 `.env` 檔案中設定：

```bash
# 中央氣象署 API
CWA_API_KEY=your_cwa_api_key_here

# 應用程式模式
APP_MODE=SIMULATION  # 或 LIVE
```

## 使用指南

### 1. 執行 Lab 1：基礎降雨地圖
```bash
jupyter notebook scripts/Week5-Student.ipynb
# 執行 Cells [1]-[9] 和 Lab 1 Step 1-4
```

### 2. 執行 Lab 2：颱風風險分析
```bash
# 繼續執行 Lab 2 Step 1-3
# 包含空間連結、緩衝區分析、風險評估
```

### 3. 查看結果
- 開啟 `outputs/rainfall_map_week5.html` 查看降雨地圖
- 開啟 `outputs/typhoon_fungwong_risk_map.html` 查看颱風風險地圖

## 技術特色

### 🌍 空間分析技術
- **坐標系統轉換**：EPSG:3826 ↔ EPSG:4326
- **緩衝區分析**：5km 降雨影響範圍
- **空間連結**：sjoin 找出風險區域內避難所
- **動態風險評估**：結合降雨強度與地形風險

### 📊 資料處理技術
- **多源資料整合**：CWA API + 本地 JSON
- **資料清理**：處理 -998 無資料值、型別轉換
- **錯誤處理**：API 失敗自動切換模擬模式
- **格式正規化**：統一不同來源的 JSON 結構

### 🗺️ 視覺化技術
- **互動式地圖**：Folium + MarkerCluster
- **條件式樣式**：根據數值動態設定顏色大小
- **多圖層控制**：降雨測站、熱力圖、避難所
- **豐富彈出視窗**：HTML 格式的詳細資訊

## 分析結果

### 📈 統計摘要
- **降雨測站**：1,256 個全台測站
- **避難所**：164 個花蓮縣避難所
- **風險分布**：低風險 45 個、中風險 15 個、高風險 54 個、極高風險 50 個

### 🌀 颱風芬莞模擬
- **最高降雨**：蘇澳測站 130.5 mm/hr
- **高降雨測站**：>30 mm/hr 共 315 個
- **影響避難所**：5km 範圍內受影響避難所數量

## 故障排除

### 常見問題
1. **API 連線失敗**：檢查 CWA_API_KEY 或切換 SIMULATION 模式
2. **坐標顯示錯誤**：確認坐標系統轉換正確
3. **顏色顯示異常**：檢查風險等級映射是否使用中文鍵值
4. **地圖載入緩慢**：使用 MarkerCluster 分組標記

## 學習心得

1. **空間分析基礎**：坐標系統是空間分析的靈魂
2. **實務資料處理**：真實資料充滿異常值和格式問題
3. **API 整合挑戰**：網路、安全、錯誤處理缺一不可
4. **視覺化藝術**：好的地圖需要技術與美學結合

---

*本專案展示了從資料獲取、處理、分析到視覺化的完整空間分析工作流程，是學習現代地理空間技術的絕佳實例。*
