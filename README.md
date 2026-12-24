# B1NEP + A2NEP

**深開挖一維與二維數值分析軟體** · Windows x64 · AnagumaPOI · [v1.0.6 版本說明與下載](https://github.com/AnagumaPOI/B1NEP_release/releases/tag/v1.0.6)

[版本與下載](https://github.com/AnagumaPOI/B1NEP_release/releases) · [安裝與授權](#安裝與授權) · [操作範例](#操作範例) · [命令提示字元](#命令提示字元)

> [!IMPORTANT]
> **官方下載聲明**
>
> B1NEP 與 A2NEP 的安裝檔及更新僅透過 [AnagumaPOI/B1NEP_release 的 GitHub Releases](https://github.com/AnagumaPOI/B1NEP_release/releases) 發布。請勿從第三方網站、非官方連結或轉載來源下載。作者無法保證非官方來源檔案的完整性與安全性。

B1NEP 與 A2NEP 將深開挖建模、分階段有限元素分析與成果檢視整合在同一套桌面程式。使用者可匯入既有模型，或在圖形介面設定擋土壁、土層、地下水位與支撐，再依施工順序逐步預覽開挖剖面。

B1NEP 以一維分析追蹤壁體位移、彎矩、剪力及支撐軸力，方便找出各階段的控制值。A2NEP 以二維網格呈現周圍地盤的變形、應力與孔隙水壓。兩者都可逐階段檢視成果，也可透過命令列接入批次分析流程。

![A2NEP 第四階段的總位移分布與變形網格](screenshots/a2-fields.png)

*四階段開挖範例。色階表示總位移（mm），畫面中的變形放大 50 倍，數值未放大。*

## 安裝與授權

> [!WARNING]
> **v1.0.6 的 MSI 未加上數位簽章**，Windows 可能顯示未知的發行者。請確認下載來源，並在下載資料夾使用 PowerShell 執行 `Get-FileHash .\B1NEP-A2NEP-1.0.6-x64.msi -Algorithm SHA256`，與版本頁的 SHA-256 核對。若不相符，請勿安裝。

1. **安裝**　從 [GitHub Releases](https://github.com/AnagumaPOI/B1NEP_release/releases) 下載並核對 MSI。雙擊執行，選擇安裝位置，完成後從桌面或開始功能表開啟 B1NEP。
2. **執行計算**　保持網路連線，匯入下方範例並執行 FEM。程式會自動確認授權。已核准的裝置會直接開始計算，即使重新安裝也無須重填資料。
3. **申請授權**　若裝置尚未申請，請填寫暱稱及電子信箱，職稱可留空。閱讀下方聲明後，按「同意並送出」。
4. **等待核准**　看到「已送出申請，等待核准」後，請私下將 `B1-` 開頭的申請編號提供給管理人。可以先關閉視窗，核准後在同一台電腦再次執行計算即可。

**管理人聯絡方式**　[dodonharry11@gmail.com](mailto:dodonharry11@gmail.com) · [Threads @bearinghsu](https://www.threads.com/@bearinghsu?igshid=NTc4MTIwNjQ2YQ==)

### 授權資料與隱私聲明

執行需要授權的功能時，若本機沒有有效授權檔，程式會先將裝置雜湊、程式名稱及版本傳送至 Cloudflare，確認裝置是否已核准。這一步不會建立申請，也不會傳送電腦名稱或聯絡資料。

按「同意並送出」後，暱稱、電子信箱、選填的職稱、電腦名稱、裝置雜湊、申請編號及程式版本會上傳至 Cloudflare 後台，供管理人審核與聯絡。**網路安全無法完全保證，建議不要使用本名或全名**，並留意電腦名稱是否含有個資。電子信箱可使用新建且能收信的帳號。

B1NEP 與 A2NEP 共用裝置授權。求解時需要連線驗證，會傳送電腦名稱、裝置雜湊、程式版本與既有授權編號。工程模型與分析結果不會隨授權請求上傳。請勿在公開討論區張貼電子信箱、申請編號、授權檔或裝置資料。

## 操作範例

範例採用 16 m 擋土壁，先開挖至 2 m，架設一道支撐後再依序開挖至 4 m、6 m。可從 [examples](examples) 開啟檔案並按 **Download raw file**，或下載 [全部範例與說明](https://github.com/AnagumaPOI/B1NEP_release/archive/refs/heads/main.zip) 後解壓縮。

| 模式 | 範例檔 | 查看重點 |
| --- | --- | --- |
| B1NEP · 1D | [Builder_Quick.rio](examples/Builder_Quick.rio) | 壁體位移、彎矩、剪力與支撐力 |
| A2NEP · 2D | [Builder_Quick_L.a2i](examples/Builder_Quick_L.a2i) | 壁體內力、地盤變形、應力與孔隙水壓 |

### 建立與檢視施工階段

按左上角程式名稱切換模式，用右上角向下箭頭匯入對應的範例。依序在 **Project** 確認幾何與壁體、**Site** 檢查土層，再到 **Stages** 用左右箭頭預覽各施工階段。

![B1NEP 施工階段編輯、三維預覽與開挖剖面](screenshots/b1-stages.png)

### 執行 FEM 與讀取成果

開啟 **FEM**，確認輸入內容後，在 B1NEP 按 **Run FEM from RIO**，在 A2NEP 按 **Run FEM**。計算完成後按 **Show results**，在 **FEM Result** 切換到 **Stage 4**。下圖由左至右為位移、彎矩與剪力，縱軸為深度。

![B1NEP 第四階段的支撐軸力、位移、彎矩與剪力](screenshots/b1-results.png)

在 A2NEP 選擇 **2D Fields**，可切換階段與顯示量，使用 **Mesh** 顯示網格。回到 **FEM Result**，按 **Export full results (.zip)** 可另存模型、各階段場量、牆體資料、結果 JSON 和計算紀錄。

<details>
<summary>查看 A2NEP 施工階段與 ZIP 匯出位置</summary>

![A2NEP 施工階段編輯畫面](screenshots/a2-stages.png)

![A2NEP 結果摘要和右上方的完整 ZIP 匯出按鈕](screenshots/a2-results.png)

</details>

> **保存成果**　桌面版的運算暫存放在 `%TEMP%\B1NEP\Runs`。程式會清理已結束且超過 7 天的暫存，Windows 也可能提早清理。需要保留的結果請在下次計算或關閉程式前另存到工程資料夾。

## 命令提示字元

以下命令適用於 Windows **CMD**。先在桌面版完成裝置授權。開啟下載後的 `examples` 資料夾，在檔案總管網址列輸入 `cmd` 並按 Enter。若安裝時選了其他位置，請修改第一行。

```bat
set "NEP=%ProgramFiles%\B1NEP"
if not exist "out" mkdir "out"
```

### B1NEP 的 RIO 分析

```bat
start "" /wait "%NEP%\B1NEP.exe" FEM "Builder_Quick.rio" "out\b1"
echo %ERRORLEVEL%
```

回傳碼為 `0` 時，開啟 `out\b1\result.txt` 查看文字成果，或以其他程式讀取 `out\b1\Builder_Quick_results.json`。省略輸出資料夾時，預設寫入輸入檔旁的 `Builder_Quick_results`。若計算失敗，可查看輸出資料夾內的 `cli_error.txt`。

只想將 RIO 解析為 JSON 時，可使用下列指令，不執行 FEM。

```bat
"%NEP%\_internal\native\B1NEP_FEM.exe" --parse "Builder_Quick.rio" > "out\model.json"
```

### A2NEP 的 A2I 分析

```bat
"%NEP%\_internal\native\A2NEP_FEM.exe" -input "Builder_Quick_L.a2i" -output "out\wall.csv" -wall-nodes "out\wall_nodes.csv" -field-output "out\fields.csv"
echo %ERRORLEVEL%
```

`wall.csv` 記錄壁體分析結果，`wall_nodes.csv` 提供牆體節點資料，`fields.csv` 包含二維場量。若只需壁體結果，可省略 `-field-output` 及其檔名以節省磁碟空間。

### 穩定性與分階段水位計算

輸入格式可參考 [stable.json](examples/stable.json) 與 [water.json](examples/water.json)。兩個命令都接受單一 JSON 物件，或由多個案例組成的 JSON 陣列。

```bat
start "" /wait "%NEP%\B1NEP.exe" STABLE "stable.json" "out\stable-result.json"
echo %ERRORLEVEL%
start "" /wait "%NEP%\B1NEP.exe" WATER "water.json" "out\water-result.json"
echo %ERRORLEVEL%
```

批次執行時請在每次計算後檢查回傳碼。非零代表未成功完成，請勿沿用先前留下的輸出檔。不同案例請指定不同的輸出路徑。

範例用於熟悉操作及檔案格式。實際工程請依現地條件確認材料參數、施工階段、邊界條件與收斂情形。
