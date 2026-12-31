**[線上閱讀 B1NEP + A2NEP 操作與介接手冊（繁體中文）](https://anagumapoi.github.io/B1NEP_release/)**

# B1NEP + A2NEP

**深開挖一維與二維數值分析軟體** · Windows x64 · AnagumaPOI · [v1.0.7 版本說明與下載](https://github.com/AnagumaPOI/B1NEP_release/releases/tag/v1.0.7)

[版本與下載](https://github.com/AnagumaPOI/B1NEP_release/releases) · [安裝與授權](#安裝與授權) · [操作範例](#操作範例) · [命令提示字元](#命令提示字元)

> [!IMPORTANT]
> **官方下載聲明**
>
> B1NEP 與 A2NEP 的安裝檔及更新僅透過 [AnagumaPOI/B1NEP_release 的 GitHub Releases](https://github.com/AnagumaPOI/B1NEP_release/releases) 發布。請勿從第三方網站、非官方連結或轉載來源下載。作者無法保證非官方來源檔案的完整性與安全性。

B1NEP 與 A2NEP 將深開挖建模、分階段有限元素分析與成果檢視整合在同一套桌面程式。使用者可匯入既有模型，或在圖形介面設定擋土壁、土層、地下水位與支撐，再依施工順序逐步預覽開挖剖面。

B1NEP 以一維分析追蹤壁體位移、彎矩、剪力及支撐軸力，方便找出各階段的控制值。A2NEP 以二維網格呈現周圍地盤的變形、應力與孔隙水壓。兩者都可逐階段檢視成果，也可透過命令列接入批次分析流程。

![A2NEP 第三階段的總位移分布與變形網格](screenshots/a2-fields.png)

*砂土開挖至 4 m，地表下 1 m 設一道 H250 支撐。第三階段的地盤最大總位移為 7.55 mm，網格變形放大 50 倍，色階顯示實際數值。*

## 安裝與授權

> [!WARNING]
> **Windows 可能顯示未知的發行者。** 請確認下載來源，並在下載資料夾使用 PowerShell 執行 `Get-FileHash .\B1NEP-A2NEP-1.0.7-x64.msi -Algorithm SHA256`，與版本頁的 SHA-256 核對。若不相符，請勿安裝。

**使用 1.0.6 或更早版本的使用者**，請手動下載 [1.0.7 安裝檔](https://github.com/AnagumaPOI/B1NEP_release/releases/download/v1.0.7/B1NEP-A2NEP-1.0.7-x64.msi)，儲存工作並關閉程式，再執行 MSI 升級。自本版起，桌面程式啟動時會向官方 GitHub 查詢最新正式版。發現較高版號時，按「前往下載」可開啟發布頁，也可選擇「稍後再說」。程式不會自動安裝更新。

1. **安裝**　從 [GitHub Releases](https://github.com/AnagumaPOI/B1NEP_release/releases) 下載並核對 MSI。雙擊執行，選擇安裝位置，完成後從桌面或開始功能表開啟 B1NEP。
2. **執行計算**　保持網路連線，匯入下方範例並執行 FEM。程式會自動確認授權。已核准的裝置會直接開始計算，即使重新安裝也無須重填資料。
3. **申請授權**　若裝置尚未申請，請填寫暱稱及電子信箱，職稱可留空。閱讀下方聲明後，按「同意並送出」。
4. **等待核准**　看到「已送出申請，等待核准」後，請私下將 `B1-` 開頭的申請編號提供給管理人。可以先關閉視窗，核准後在同一台電腦再次執行計算即可。
5. **管理人聯絡方式**　[dodonharry11@gmail.com](mailto:dodonharry11@gmail.com) · [Threads @bearinghsu](https://www.threads.com/@bearinghsu?igshid=NTc4MTIwNjQ2YQ==)

### 授權資料與隱私聲明

若本機沒有有效授權檔，會跳出申請畫面，按「同意並送出」後，暱稱、電子信箱、選填的職稱、電腦內建名稱、申請編號及程式版本會上傳至 Cloudflare 後台。**這是為了方便後台未來版本管理，不是要蒐集個資，所以建議「不要使用本名或全名」、「電子信箱可使用新建且能收信的帳號即可」**，並留意電腦名稱是否含有個資。

B1NEP 與 A2NEP 共用裝置授權。求解時需要連線驗證，會傳送電腦名稱、裝置雜湊、程式版本與既有授權編號，使用過程中的輸入、輸出資料皆不會上傳。

## 操作範例

### 砂土開挖 4 m，架設一道 H250 水平支撐

[下載完整範例 ZIP](https://github.com/AnagumaPOI/B1NEP_release/archive/refs/heads/main.zip) 後，解壓縮並開啟 `examples` 資料夾。也可以點選下表的檔案，再按 **Download raw file** 單獨下載。

| 想查看的成果 | 使用模式 | 匯入檔案 |
| --- | --- | --- |
| 壁體位移、彎矩、剪力與支撐軸力 | B1NEP · 1D | [Sand_4m_H250.rio](examples/Sand_4m_H250.rio) |
| 壁體內力、周圍地盤變形與應力分布 | A2NEP · 2D | [Sand_4m_H250_L.a2i](examples/Sand_4m_H250_L.a2i) |

開挖區長 20 m、寬 10 m，擋土壁深 16 m。地表下 24 m 內都是砂土，摩擦角 **φ = 30°**、凝聚力 **c = 0**。坑內外地下水位均在地表下 **10 m**，比最終開挖面低 6 m。全程不降水、不回填。

### 1. 匯入模型，確認施工順序

按左上角程式名稱切換模式，再按右上角的向下箭頭匯入對應檔案。到 **Stages** 用左右箭頭逐步預覽。

| 階段 | 施工動作 | 當時開挖深度 |
| --- | --- | ---: |
| Stage 1 | 先開挖，留出架設支撐的空間 | 1.5 m |
| Stage 2 | 在地表下 1 m 架設 H 250×250×9×14 水平支撐，跨距 10 m，沿牆間距 5 m，預力為零 | 1.5 m |
| Stage 3 | 保留支撐，繼續開挖至坑底 | 4 m |

![B1NEP 三個施工階段，右側顯示開挖 4 m、支撐深度 1 m 和地下水位 10 m](screenshots/b1-stages.png)

### 2. 執行 FEM，讀取最後一階的成果

開啟 **FEM**。在 B1NEP 按 **Run FEM from RIO**，在 A2NEP 按 **Run FEM**。完成後按 **Show results**，在 **FEM Result** 選擇 **Stage 3**。

下表列出 v1.0.6 實跑結果，方便核對是否選對模式與階段。支撐軸力的負號表示受壓。

| 模式 | 壁體最大水平位移 | 每支支撐軸力 |
| --- | ---: | ---: |
| B1NEP · 1D | 1.300 mm | −15.87 tf |
| A2NEP · 2D | 0.830 mm | −14.90 tf |

![B1NEP 第三階段的支撐軸力、壁體水平位移、彎矩與剪力](screenshots/b1-results.png)

### 3. 查看 A2NEP 的地盤變形

在 **2D Fields** 選擇 **Stage 3** 和 **Total displacement**，勾選 **Mesh** 即可看到頁首的變形網格。色階表示地盤節點的總位移。上表的 0.830 mm 則是壁體的水平位移。

<details>
<summary>展開 A2NEP 施工階段、壁體成果與 ZIP 匯出畫面</summary>

![A2NEP 第三階段，H250 支撐間距 5 m，兩側水位深度均為 10 m](screenshots/a2-stages.png)

回到 **FEM Result**，按右上角 **Export full results (.zip)**，可另存模型、各階段場量、牆體資料、結果 JSON 和計算紀錄。

![A2NEP 第三階段的壁體成果與右上角完整 ZIP 匯出按鈕](screenshots/a2-results.png)

</details>

> **保存成果**　桌面版的運算暫存放在 `%TEMP%\B1NEP\Runs`。程式會清理已結束且超過 7 天的暫存，Windows 也可能提早清理。需要保留的結果請在下次計算或關閉程式前另存到工程資料夾。

範例供操作練習。實際工程請依現地條件確認材料參數、施工階段、邊界條件與收斂情形。

## 命令提示字元

先在桌面版完成授權，再開啟 Windows **CMD**。每次開啟新視窗，先設定一次安裝位置。若安裝在其他資料夾，請改成實際路徑。

```bat
set "NEP=C:\B1NEP"
```

**把方括號連同裡面的文字換成實際路徑，保留雙引號。** 輸入檔要包含副檔名。輸出若是檔案，請先建立存放它的資料夾。

### B1NEP｜輸入 RIO，輸出到一個資料夾

```bat
start "" /wait "%NEP%\B1NEP.exe" FEM "[輸入檔(.rio)]" "[輸出資料夾]"
```

完成後，在輸出資料夾開啟 `result.txt` 查看文字成果，或讀取檔名以 `_results.json` 結尾的計算結果。

### A2NEP｜輸入 A2I，輸出壁體資料

```bat
"%NEP%\_internal\native\A2NEP_FEM.exe" -input "[輸入檔(.a2i)]" -output "[壁體成果檔(.csv)]"
```

<details>
<summary>同時輸出牆體節點和二維場量</summary>

```bat
"%NEP%\_internal\native\A2NEP_FEM.exe" ^
  -input "[輸入檔(.a2i)]" ^
  -output "[壁體成果檔(.csv)]" ^
  -wall-nodes "[牆體節點檔(.csv)]" ^
  -field-output "[二維場量檔(.csv)]"
```

三個輸出檔請使用不同路徑。二維場量通常較大，需要時再加上 `-field-output`。

</details>

<details>
<summary>只將 RIO 轉成模型 JSON</summary>

```bat
"%NEP%\_internal\native\B1NEP_FEM.exe" --parse "[輸入檔(.rio)]" > "[模型輸出檔(.json)]"
```

這個命令只解析模型，不執行 FEM。

</details>

<details>
<summary>穩定性檢核與分階段水位計算</summary>

**穩定性檢核**　[查看輸入格式](examples/stable.json)

```bat
start "" /wait "%NEP%\B1NEP.exe" STABLE "[輸入檔(.json)]" "[穩定性成果檔(.json)]"
```

**分階段水位**　[查看輸入格式](examples/water.json)

```bat
start "" /wait "%NEP%\B1NEP.exe" WATER "[輸入檔(.json)]" "[水位成果檔(.json)]"
```

兩個命令都接受單一 JSON 物件或案例陣列。輸入和輸出請使用不同檔案。

</details>

批次執行時，可在每次計算後立即輸入 `echo %ERRORLEVEL%`。回傳 `0` 表示執行成功。若回傳其他數字，請先檢查錯誤，避免讀到上次留下的成果。
