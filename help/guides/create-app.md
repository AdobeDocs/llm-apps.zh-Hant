---
title: 建立您的應用程式
description: 從您的網站在Playground中建立Adobe LLM應用程式，或將您自己的存放庫新增到Cloud Manager。
source-git-commit: 2dcff804a95a6efba55312810e0b5744df882a00
workflow-type: tm+mt
source-wordcount: '2462'
ht-degree: 1%
---

# 建立您的應用程式 {#create-first-app}

>[!IMPORTANT]
>
>所有AEM Sites Cloud Service客戶都可使用LLM應用程式來開發及管理自己的應用程式。 一旦計數開始，每個應用程式呼叫都會計入客戶的AEM Sites內容請求。 Adobe會在計量生效前宣告計量速率和開始日期。

LLM應用程式需要兩個存放庫，一個存放庫用於其動作處理常式，另一個存放庫用於其Widget，加上執行它們的服務。 如[總覽](/help/overview/overview.md#key-concepts)中所述，**動作處理常式**&#x200B;會執行工作，例如尋找產品，而&#x200B;**Widget**&#x200B;會將結果呈現為交談中的互動式體驗。 [!DNL Adobe I/O Runtime]會執行已部署的處理常式，而[!DNL Edge Delivery Services]會提供Widget。

**在本指南中：**&#x200B;瞭解如何在遊樂場和您自己的存放庫之間進行選擇，以及如何使用每個選項建立應用程式。 然後測試Playground應用程式，或繼續為您擁有自己的存放庫的應用程式[建立動作](/help/guides/creating-actions.md)。

## 選擇如何建立您的應用程式 {#choose-option}

開啟[Adobe LLM應用程式](https://experience.adobe.com/llm-apps)。 歡迎頁面提供兩種建立應用程式的方法：

![歡迎頁面 — 建立LLM應用程式並在遊樂場中嘗試；紅色外框標示兩個選項](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL 在遊樂場中試用]** | **[!UICONTROL 建立LLM應用程式]** |
|---|---|---|
| 使用它可以 | 使用從您的網站建置的立即可用測試應用程式，在幾分鐘內探索體驗。 | 在您擁有的存放庫中建立應用程式。 |
| 您提供 | 應用程式名稱、您的網站URL、AEM程式和資料區域。 | 兩個存放庫已新增至[!DNL Cloud Manager]、應用程式名稱和資料區域。 |
| 存放庫 | Adobe會在[!DNL GitHub]上建立並代管這些專案。 您可以邀請共同作業人員一起工作。 | 您的存放庫，位於[!DNL GitHub]、[!DNL GitHub Enterprise]、[!DNL GitLab]、[!DNL Bitbucket]或[!DNL Azure DevOps]。 |
| 動作 | Adobe會分析您的網站、產生動作、審查動作，並自動將應用程式部署到Stage （通常在30到40分鐘內）。 | 您可以從應用程式頁面開始產生動作，或自行建立動作，然後檢閱並部署。 |
| 下一步 | [使用測試連結測試應用程式](#use-the-playground)。 | [建立動作](/help/guides/creating-actions.md)。 |

UI將Playground描述為沙箱環境：您的生產網站、應用程式和現有設定沒有變更。 您尚無法將Playground應用程式移動到您自己的存放庫。 請參閱[移至您自己的存放庫](#move-to-your-own-repositories)。

## 建立遊樂場應用程式 {#playground}

1. 在歡迎頁面中，選取&#x200B;**[!UICONTROL 在遊樂場中試用]**。 您也可以在具有您自己的存放庫的應用程式頁面上，從&#x200B;**您的應用程式**&#x200B;旁的功能表中選取&#x200B;**[!UICONTROL 建立遊樂場應用程式]**。
1. 輸入&#x200B;**[!UICONTROL LLM應用程式名稱]**。 使用可識別品牌或體驗的名稱，例如&#x200B;*Frescopa咖啡*。
1. 輸入代表您品牌的產品、服務或客戶工作的公用網站的&#x200B;**[!UICONTROL 網站URL]**，例如`https://frescopa.coffee/`。 平台會分析此網站，以產生應用程式的動作。 使用您有權分析的網站。
1. Select **[!UICONTROL 檢查網站]**。 此平台在開啟網站時的方式，與產生期間相同，最多可能需要一分鐘。 當&#x200B;**[!UICONTROL 我們到達您的網站時繼續。]** 隨即顯示。 如果檢查報告無法存取網站，請更正位址並再次檢查。
1. 在&#x200B;**[!UICONTROL 誰可以管理此應用程式？]**&#x200B;下，選取AEM程式。 在該程式中具有AEM開發人員角色的使用者可以建立和部署應用程式。 您的AEM程式未變更。
1. 在&#x200B;**[!UICONTROL 應用程式見解資料區域]**&#x200B;下，選擇&#x200B;**[!UICONTROL 美國(US)]**&#x200B;或&#x200B;**[!UICONTROL 歐洲(EU)]**。
1. Select **[!UICONTROL 建立應用程式]**。

![建立您的LLM應用程式 — 使用應用程式名稱、已檢查的網站URL、AEM程式和資料區域的遊樂場應用程式詳細資料；紅色大綱標籤網站URL並檢查網站](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>應用程式建立後，無法變更AEM程式和應用程式見解資料區域。 區域會決定應用程式的Application Insights資料儲存位置。

若要離開而不建立應用程式，請選取&#x200B;**[!UICONTROL 取消]**，然後選取&#x200B;**[!UICONTROL 捨棄]**。

### 等待遊樂場準備就緒 {#playground-setup}

應用程式頁面顯示&#x200B;**[!UICONTROL 我們正在使用目前的階段設定您的遊樂場]**，從設定工作區和建置動作到建置測試環境。 安裝程式通常需要30到40分鐘。 您可以離開頁面；設定會在背景中繼續。

在安裝期間，平台：

1. 建立應用程式的存放庫並連線Widget網站。
1. 分析網站並識別應用程式的客戶工作。
1. 產生動作：中繼資料、含測試的處理常式和Widget。
1. 檢閱產生的動作並將應用程式部署到Stage。

如果安裝失敗，請閱讀&#x200B;**[!UICONTROL 安裝未完成]**&#x200B;下的訊息，並選取&#x200B;**[!UICONTROL 重試]**。 如果頁面無法檢查進度，安裝程式會在背景中繼續；請選取&#x200B;**[!UICONTROL 再次檢查]**。 如果頁面顯示&#x200B;**[!UICONTROL 您的應用程式未部署到Stage]**，請[檢閱動作](/help/guides/creating-actions.md#review-generated-actions)並親自[部署應用程式](/help/guides/deploy-your-app.md)。

>[!IMPORTANT]
>
>產生的處理常式會使用您網站中的代表性範例資料。 Playground不會將您的應用程式連線至生產API、即時詳細目錄、付款服務或預訂系統。

### 使用遊樂場 {#use-the-playground}

安裝完成時，應用程式頁面會顯示您的&#x200B;**啟動路徑**&#x200B;和&#x200B;**如何使用遊樂場**：

![遊樂場應用程式頁面 — 您的啟動路徑、測試環境連結、產生的動作包含Widget預覽和部署；紅色外框標示複製URL、管理動作和部署](/help/assets/guide-infrastructure/playground-home.png)

1. **測試您的應用程式並與您的隊友共用連結。** Select **[!UICONTROL 複製URL]**&#x200B;以複製應用程式的Stage MCP伺服器URL **[!UICONTROL 測試環境]**&#x200B;連結。 使用它在[ChatGPT](/help/guides/test-in-chatgpt.md)或[Claude](/help/guides/test-in-claude.md)中測試應用程式，並與您的團隊共用。 Select **[!UICONTROL 如需測試指引，請參閱指引]**。
1. **檢查我們為您建立的動作和Widget。** 每個卡片都會顯示動作及其Widget的預覽。 Select **[!UICONTROL 管理動作]**&#x200B;以開啟動作、編輯動作或新增動作。 請參閱[檢閱產生的動作](/help/guides/creating-actions.md#review-generated-actions)。
1. **自訂您的應用程式並部署您的變更。** 變更處理常式存放庫中的商業邏輯或Widget存放庫中的UI，然後選取&#x200B;**[!UICONTROL 部署]**。 Select **[!UICONTROL 自訂指南]**&#x200B;以取得說明。 請參閱[自訂產生的處理常式](/help/guides/customize-handler.md)和[自訂產生的Widget](/help/guides/widgets.md)。

### 在遊樂場存放庫中工作 {#playground-repository-access}

Adobe在[!DNL GitHub]上代管Playground應用程式的存放庫。 若要使用它們，請開啟應用程式的&#x200B;**[!UICONTROL 設定]**，然後開啟&#x200B;**[!UICONTROL 一般]**。 在&#x200B;**[!UICONTROL 存放庫存取]**&#x200B;之下：

1. 輸入&#x200B;**[!UICONTROL GitHub使用者名稱]**。 共同作業人員不需要屬於您的組織。
1. 在&#x200B;**[!UICONTROL 存取]**&#x200B;下，選取&#x200B;**[!UICONTROL 可以編輯]**&#x200B;或&#x200B;**[!UICONTROL 可以檢視]**。
1. Select **[!UICONTROL 邀請]**。

![應用程式設定 — 含遮罩存放庫名稱的存放庫區段，以及含GitHub使用者名稱、存取和邀請控制項的存放庫存取權](/help/assets/guide-infrastructure/playground-repository-access.png)

每個邀請都會提供對兩個存放庫的存取權。 一個應用程式最多可以有10個共同作業人員。 上述&#x200B;**[!UICONTROL 存放庫]**&#x200B;區段列出存放庫；應用程式建立後，就無法變更這些存放庫。

### 移至您自己的存放庫 {#move-to-your-own-repositories}

**您的啟動路徑**&#x200B;會繼續進行&#x200B;**移轉**、**提交至平台**&#x200B;以及&#x200B;**上線**。 將Playground應用程式移轉至您自己的存放庫目前無法使用。 若要移至您現在擁有的存放庫，[請使用您自己的存放庫建立應用程式](#your-own-repositories)；平台仍會從您的網站產生其動作。 您也可以聯絡AEM支援，取得移動應用程式的協助。

## 建立具有您自己的存放庫的應用程式 {#your-own-repositories}

在歡迎頁面上，選取&#x200B;**[!UICONTROL 建立LLM應用程式]**。 您也可以在具有您自己的存放庫的應用程式頁面上，從&#x200B;**您的應用程式**&#x200B;旁的功能表中選取&#x200B;**[!UICONTROL 建立新的應用程式]**。 **[!UICONTROL 建立您的LLM應用程式]**&#x200B;精靈有三個步驟：

**動作基礎結構設定→Widget基礎結構設定→應用程式詳細資料。**

[!DNL LLM Apps]使用您的Adobe帳戶透過[!DNL Cloud Manager]到達您的存放庫。 您未安裝[!DNL GitHub]應用程式。

### 開始之前 {#own-repositories-prerequisites}

- 存取應用程式所屬的[!DNL Cloud Manager]程式。
- 兩個存放庫，一個用於動作處理常式，另一個用於Widget。 空白的存放庫沒有問題，包括僅包含其Git主機建立的README的存放庫。
- 兩個存放庫[都已新增至Cloud Manager](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-manager/content/managing-code/external-repositories)作為私人存放庫，其擁有權已驗證，且狀態為&#x200B;**就緒**。 [!DNL Cloud Manager]必須能夠寫入它們；唯讀存取權杖是不夠的。

只會列出您自行託管的存放庫。 不支援[!DNL Cloud Manager]中由Adobe託管的存放庫。

#### 您的Widget存放庫是Edge Delivery Services網站 {#widget-repository-is-an-eds-site}

Widget是從[!DNL Edge Delivery Services] (EDS)網站提供，您的Widget存放庫儲存該網站的程式碼。 確定Widget存放庫屬於EDS網站，或將會屬於。 有兩種方式可設定一個：

- **任何Git提供者，請自備Git。** 在[!DNL Cloud Manager]中建立EDS網站，並使用&#x200B;**自備Git**&#x200B;將其連結到您的存放庫。 [!DNL Cloud Manager]然後將存放庫的程式碼同步至網站。 請在啟動精靈之前執行此動作。 參閱[自備Git](https://www.aem.live/developer/byo-git)。
- **具有AEM程式碼同步的[!DNL GitHub]存放庫。** 自行設定EDS網站，如同[Edge Delivery Services教學課程](https://www.aem.live/developer/tutorial)。 精靈會引導您完成安裝AEM Code Sync，以及在驗證存放庫後檢查存取權。

Widget步驟會偵測適用的情況。 請參閱[設定Widget基礎結構](#set-up-the-widget-infrastructure)。

>[!TIP]
>
>即使貴公司已擁有EDS網站，請為您的[!DNL LLM Apps] Widget建立個別的EDS網站。

>[!NOTE]
>
>對於空白的存放庫，驗證會寫入初始專案檔案。 在選取&#x200B;**[!UICONTROL 驗證存放庫]**&#x200B;之前，請選擇此應用程式的存放庫。

### 設定動作基礎結構

動作存放庫包含當LLM平台叫用動作時所執行的伺服器端處理常式與測試。

1. 在&#x200B;**[!UICONTROL Cloud Manager程式]**&#x200B;下，選取包含動作存放庫的程式。
2. 在&#x200B;**[!UICONTROL Cloud Manager存放庫]**&#x200B;下，選取動作存放庫。 如果遺失該清單，請在[!DNL Cloud Manager]中新增該清單，並附上&#x200B;**[!UICONTROL 前往Cloud Manager]**，然後重新整理清單。
3. Select **[!UICONTROL 驗證存放庫]**。 驗證會使用Adobe LLM應用程式範本初始化空白的存放庫。 現有的存放庫必須包含相容的動作專案。
4. 當顯示&#x200B;**[!UICONTROL 已驗證的存放庫]**&#x200B;時，請選取&#x200B;**[!UICONTROL 下一步]**。

![動作基礎結構設定 — 已選取Cloud Manager程式和存放庫，已驗證存放庫](/help/assets/guide-infrastructure/action-repository.png)

平台會將產生的動作程式碼推送至此存放庫的分支。 選取&#x200B;**[!UICONTROL 標籤為已檢閱]**&#x200B;會合併分支。 請參閱[建立動作](/help/guides/creating-actions.md)。

### 設定Widget基礎結構 {#set-up-the-widget-infrastructure}

Widget是附加至動作（例如產品卡片或預訂表單）的可選視覺回應。 Edge Delivery Services (EDS)會從使用您Widget存放庫的網站提供這些服務。

1. 在&#x200B;**[!UICONTROL Widget來源]**&#x200B;底下，手動選取&#x200B;**[!UICONTROL Select Widget存放庫]**。

   ![Widget基礎結構設定 — 手動使用Select Widget存放庫的Widget來源](/help/assets/guide-infrastructure/widget-source.png)

2. 在&#x200B;**[!UICONTROL Cloud Manager程式]**&#x200B;底下，選取包含介面工具儲存庫的程式。 它可能與動作存放庫的程式不同。
3. 在&#x200B;**[!UICONTROL Edge Delivery Services存放庫]**&#x200B;下，選取Widget存放庫。 請勿選取動作存放庫。
4. Select **[!UICONTROL 驗證存放庫]**。 驗證會使用AEM範本初始化空的存放庫。 現有的存放庫必須是相容的EDS專案。

後續動作取決於託管Widget存放庫的位置。

#### 其他提供者上的Widget存放庫（自備Git） {#widget-repository-byog}

對於[!DNL GitLab]、[!DNL Bitbucket]、[!DNL Azure DevOps]或[!DNL GitHub Enterprise]上的存放庫，驗證會找到[!DNL Cloud Manager]連結到存放庫的EDS網站。 精靈會在&#x200B;**[!UICONTROL Edge Delivery Services網站]**&#x200B;下顯示網站。

![Widget基礎架構設定 — Widget存放庫已驗證，且Cloud Manager將其同步至](/help/assets/guide-infrastructure/widget-repository.png)的Edge Delivery Services網站

[!DNL Cloud Manager]會將存放庫的程式碼同步至該網站，因此您不需要AEM程式碼同步。 Select **[!UICONTROL 下一步]**。

如果驗證報告未連結任何網站，請使用&#x200B;**自備Git**&#x200B;將存放庫連結到[!DNL Cloud Manager]中的EDS網站，然後再次驗證。 參閱[自備Git](https://www.aem.live/developer/byo-git)。

#### GitHub上的Widget存放庫 {#widget-repository-github}

[!DNL GitHub]存放庫使用AEM程式碼同步來發佈其程式碼。 驗證後，精靈會顯示&#x200B;**[!UICONTROL 安裝AEM程式碼同步]**。 使用相同的Adobe帳戶來存取[!DNL LLM Apps]、AEM網站存取權和DA寫入存取權。

##### 設定AEM網站存取權 {#aem-site-access}

**新安裝：** Select **[!UICONTROL 安裝AEM Code Sync]**，並授與它存取Widget存放庫的許可權。 完成安裝確認頁面上的安裝精靈，將自己新增為網站管理員。

**現有的EDS網站：**&#x200B;請保持您的AEM程式碼同步安裝，並確認其涵蓋選取的Widget存放庫。 請要求現有網站管理員在`https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>`開啟AEM使用者管理員，並以`admin`角色新增您的Adobe帳戶。 您不需要重新安裝Code Sync。

將`<org>`和`<site>`取代為您的AEM組織和網站名稱。 您的網站管理員可以確認這些值。

##### 授予DA寫入許可權 {#da-write-access}

針對新網站和現有網站，請要求DA組織管理員：

1. 在`https://da.live/config#/<org>/`開啟DA設定，將`<org>`取代為儲存網站內容的DA組織。
2. 開啟&#x200B;**許可權**&#x200B;工作表。 如果工作表不存在，請選取&#x200B;**[!UICONTROL 新增工作表]**，將其命名為`permissions`，並新增欄標題&#x200B;**路徑**、**群組**&#x200B;和&#x200B;**動作**。 您也可以新增&#x200B;**註解**&#x200B;欄來說明每個規則。
3. 新增授與您Adobe帳戶寫入網站中所有內容的存取權的資料列：在&#x200B;**路徑**&#x200B;中使用網站的內容路徑，**群組**&#x200B;中使用您的Adobe帳戶電子郵件，並在&#x200B;**動作**&#x200B;中使用`write`。 儲存設定。

   ![DA許可權表，顯示群組資料欄中的範例帳戶，以及動作資料欄中的寫入許可權](/help/assets/guide-infrastructure/da-write-permissions.png)

   熒幕擷圖使用虛構的帳戶。 將`widget-author@example.com`取代為您的Adobe帳戶電子郵件，並使用您網站的內容路徑，而非整個組織的`/ + **`範例。 `CONFIG`列是組態管理員的專用資料列；您不需要變更它即可授與內容存取權。

AEM網站角色不授予DA寫入許可權。 您不需要整個組織的寫入許可權。

如需設定DA許可權的詳細資訊，請參閱[許可權和安全性](https://www.aem.live/docs/ew/administering/permissions)。

##### 驗證AEM設定 {#validate-aem-setup}

1. 返回[!DNL LLM Apps]並選取&#x200B;**[!UICONTROL 驗證AEM設定]**。
2. 當顯示&#x200B;**[!UICONTROL AEM安裝程式已驗證]**&#x200B;時，請選取&#x200B;**[!UICONTROL 下一步]**。

如果驗證失敗，請依照訊息檢查[AEM網站存取權](#aem-site-access)或[DA寫入存取權](#da-write-access)，然後再次驗證。

>[!NOTE]
>
>精靈將&#x200B;**[!UICONTROL 使用Cloud Manager Edge Delivery Services]**&#x200B;標籤為&#x200B;**[!UICONTROL 即將推出]**，不允許選取。 使用手動Widget存放庫選項。

## 輸入應用程式詳細資料 {#app-details}

最後一個精靈步驟是&#x200B;**[!UICONTROL 應用程式詳細資料]**。

1. 輸入&#x200B;**[!UICONTROL LLM應用程式名稱]**。 使用可識別品牌或體驗的名稱，例如&#x200B;*Frescopa咖啡*。
2. 在&#x200B;**[!UICONTROL 誰可以管理此應用程式？]**&#x200B;底下，精靈會顯示您的動作存放庫的程式。 無法在此變更。
3. 在&#x200B;**[!UICONTROL 應用程式見解資料區域]**&#x200B;下，選擇&#x200B;**[!UICONTROL 美國(US)]**&#x200B;或&#x200B;**[!UICONTROL 歐洲(EU)]**。
4. Select **[!UICONTROL 建立應用程式]**。

>[!IMPORTANT]
>
>應用程式建立後，無法變更AEM程式和應用程式見解資料區域。 區域會決定應用程式的Application Insights資料儲存位置。

如果沒有可用的AEM程式，請向您的管理員要求存取權。 如果載入程式失敗，請選取&#x200B;**[!UICONTROL 重試載入程式]**。

精靈會在建立後開啟應用程式頁面。 建立應用程式&#x200B;**不會**&#x200B;產生啟動動作；請從應用程式頁面啟動。

若要稍後檢查存放庫，請開啟應用程式的&#x200B;**[!UICONTROL 設定]**。 **[!UICONTROL 存放庫]**&#x200B;區段會顯示每個存放庫的程式和名稱，以及針對使用自攜Git的Widget存放庫，其EDS網站和來源。 應用程式建立後，便無法變更存放庫。

![應用程式設定 — 含範本和Edge Delivery Services存放庫的存放庫區段，包括連結的網站和來源](/help/assets/guide-infrastructure/settings-repositories.png)

先前使用Adobe LLM Apps [!DNL GitHub]應用程式建立的應用程式可繼續使用現有的存放庫。

## 後續步驟

- **遊樂場應用程式：** [使用測試連結來測試它](#use-the-playground)，然後[自訂處理常式](/help/guides/customize-handler.md)和[介面工具集](/help/guides/widgets.md)。
- **使用您自己的存放庫：**&#x200B;繼續執行[建立動作](/help/guides/creating-actions.md)以分析網站或自行建立動作。

如需動作中繼資料、處理常式、Widget和已部署的MCP伺服器之間的關係，請參閱[應用程式如何連線在一起](/help/guides/app-architecture.md)。
