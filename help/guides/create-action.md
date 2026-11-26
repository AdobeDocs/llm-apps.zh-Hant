---
title: 從頭開始建立動作
description: 在Adobe LLM應用程式中定義動作，然後使用AI編碼助理或手動建立其處理常式和EDS Widget，並進行測試和部署。
source-git-commit: a01299ed1498ad865a87dffed1d956e049a76586
workflow-type: tm+mt
source-wordcount: '2431'
ht-degree: 0%
---

# 從頭開始建立動作 {#create-action-from-scratch}

>[!IMPORTANT]
>
>所有AEM Sites Cloud Service客戶都可使用LLM應用程式來開發及管理自己的應用程式。 一旦計數開始，每個應用程式呼叫都會計入客戶的AEM Sites內容請求。 Adobe會在計量生效前宣告計量速率和開始日期。

>[!NOTE]
>
>本指南假設您已基本熟悉Adobe Edge Delivery Services (EDS)。 如果您是EDS的新手，請先閱讀[EDS開發人員教學課程](https://www.aem.live/developer/tutorial)和[探索區塊](https://www.aem.live/docs/exploring-blocks)以瞭解基本知識（區塊、`decorate`函式和EDS專案結構），然後再連線Widget。

新增平台未建立的功能。 在[!DNL LLM Apps]中定義動作，然後建置其處理常式，如果動作顯示視覺化結果，則建置其Widget。

**在本指南中：**&#x200B;瞭解如何使用AI編碼助理建立新動作，該助理會為您寫入和檢查處理常式和Widget。 後續章節將詳細說明每個零件，以供檢閱或手動建立動作。

針對您的第一個應用程式，從[建立您的應用程式](/help/guides/create-app.md)開始，然後[建立動作](/help/guides/creating-actions.md)。 「建立動作」指南說明從網站自動產生和手動建立。

## 開始之前

您需要：

- LLM應用程式
- 存取應用程式的處理常式和EDS存放庫。 若為Playground應用程式，[請邀請您成為共同作業人員](/help/guides/create-app.md#playground-repository-access)。

## 動作如何結合在一起

一個動作最多有四個部分，每個部分位於不同的位置：

| 部分 | 其所在位置 | 作用 |
|---|---|---|
| 動作中繼資料 | [!DNL LLM Apps] UI | 名稱、程式碼識別碼、說明、輸入引數和Widget設定。 LLM平台會使用說明來決定何時呼叫動作。 |
| 處理常式 | 處理常式存放庫，`actions/<code-identifier>/index.js` | LLM平台呼叫動作時執行。 傳回`content`中的文字和`structuredContent`中Widget的資料。 |
| Widget區塊 | EDS存放庫，`blocks/<code-identifier>/` | 在LLM平台內呈現處理常式的`structuredContent`。 |
| Widget頁面 | 您的EDS內容，已發佈 | 包含區塊的頁面。 其URL是動作的&#x200B;**[!UICONTROL Widget URL]**。 |

當使用者的提示符合動作時，LLM平台會呼叫處理常式。 然後它會載入Widget頁面，並將處理常式結果傳遞至區塊。 純文字動作只需要中繼資料和處理常式。

## 使用AI編碼助理建立動作 {#build-with-ai}

每個處理常式存放庫都包含`.claude/skills/`中的代理程式技能`llm-apps-action-author`。 代理程式技能是AI編碼助理為符合任務載入的一組指示和指令碼。 根據動作的程式碼識別碼和輸入引數，技能會指示助理員：

- 編寫處理常式、其測試和範例輸入。
- 寫入EDS Widget區塊，以便讀取處理常式傳回的精確資料。
- 執行檢查：測試、lint，以及處理常式與區塊之間的合約檢查。
- 說明[!DNL LLM Apps]中剩餘的步驟，以及您的EDS內容，並填入URL。

若要使用助理建立動作：

1. 依照[建立動作中繼資料](#create-the-action-metadata)的說明，在[!DNL LLM Apps]中建立動作。 記下其&#x200B;**[!UICONTROL 代碼識別碼]**&#x200B;和輸入引數。 如果您不確定如何描述此動作，請在儲存之前向助理尋求描述相關協助。
1. 將處理常式存放庫和EDS存放庫複製到相同的父資料夾：

   ```text
   my-app/        ← handler repository
   my-app-eds/    ← EDS repository
   ```

   此技能會尋找名稱類似處理常式存放庫的EDS存放庫，其尾碼為`-eds`。 否則，請在提示中包含EDS存放庫路徑。

1. 在AI編碼助理中開啟處理常式存放庫。 如果助理未自動從`.claude/skills/`載入技能，請以[讀取`.claude/skills/llm-apps-action-author/SKILL.md`並跟隨它]開始您的提示。
1. 輸入提示，為程式碼識別碼、輸入引數、動作是否有Widget及其功能命名。 請參閱下列範例。
1. 檢閱變更和摘要。 然後完成助理員列出的步驟：推送兩個存放庫、[發佈Widget頁面](#publish-the-widget-page)、設定Widget URL，以及[部署和測試](#deploy-and-test)。

### 提示範例

使用呼叫API的Widget執行動作：

```text
I created the action search-products in LLM Apps. Its parameters are category
(string, optional) and query (string, optional). Implement the handler: call the
product API whose origin is in the PRODUCT_API_ORIGIN app variable and return the
matching products. Create its EDS widget block in ../my-app-eds that shows the
products as cards.
```

預留位置動作，若要先嘗試端對端流程：

```text
I created the action savings-calculator with no parameters. Write a placeholder
handler and a static EDS widget block for it.
```

純文字動作：

```text
Implement the text-only action order-status. It takes order_id (string, required)
and returns the order status as text. It has no widget.
```

動作尚不存在：

```text
I want an action that compares two products side by side. Walk me through creating
it in LLM Apps, help me write its description, then implement it.
```

變更為現有動作：

```text
I added the parameter max_results (integer, optional) to search-products in
LLM Apps. Update the handler, tests, and widget block.
```

>[!IMPORTANT]
>
>合併產生的程式碼前，請先檢閱程式碼，就像檢閱任何貢獻一樣。 助理會建立有效且經過測試的起點；生產行為（例如API和最終Widget設計的錯誤處理）由您負責。

本指南的其餘部分詳細說明每個步驟。 用它來檢閱助理的工作，或手動建立動作。

## 計畫動作

圍繞一個清除的使用者任務設計每個動作。 在開啟UI之前，請定義：

- **意圖** — 使用者嘗試達到的目的。
- **描述** — 何時選取動作。
- **輸入** — 使用者需要的最少資訊。
- **結果** — 處理常式傳回的文字和結構化資料。
- **行為** — 動作會讀取資料、變更資料或呼叫外部系統。
- **Widget** — 結果是否需要視覺介面。

例如，將此計畫用於&#x200B;**搜尋產品**&#x200B;動作：

```text
Intent: Find products matching a category or search phrase
Inputs:
  category: optional string
  query: optional string
Result:
  content: text summary
  structuredContent: products and total count
Behavior: read-only, idempotent, open-world
Widget: product cards
```

將相關但不同的工作分開。 針對產品搜尋和產品購買使用個別動作，因為這些工作具有不同的輸入、風險和確認需求。

## 建立動作中繼資料 {#create-the-action-metadata}

開啟應用程式並選取&#x200B;**[!UICONTROL 動作]**，然後選取&#x200B;**[!UICONTROL 建立動作]**。

**[!UICONTROL 建立新動作]**&#x200B;對話方塊有四個標籤： **[!UICONTROL 動作詳細資料]**、**[!UICONTROL LLM Widget詳細資料]**、**[!UICONTROL 應用程式深入分析]**&#x200B;以及&#x200B;**[!UICONTROL ChatGPT擴充功能]**。 對話方塊會在&#x200B;**[!UICONTROL 動作詳細資料]**&#x200B;開啟。 儲存的動作編輯器會使用相同的標籤。

選用的&#x200B;**[!UICONTROL ChatGPT擴充功能]**&#x200B;設定可讓使用者直接開啟應用程式、使用自訂檔案檢視器，或在支援使用者端的撰寫器中尋找資源。 在對應動作和Widget行為準備就緒後設定這些專案。 請參閱[設定ChatGPT擴充功能](/help/guides/chatgpt-extensions.md)。

### 輸入動作資訊和輸入引數

![建立新動作 — 動作詳細資訊，包含動作名稱、程式碼識別碼、說明和兩個輸入引數](/help/assets/guide-create-action/action-basic-info.png)

在&#x200B;**[!UICONTROL 動作資訊]**&#x200B;下，輸入：

- **[!UICONTROL 動作名稱]** — 簡短的工作名稱，例如&#x200B;*搜尋產品*。
- **[!UICONTROL 描述]** — 說明何時使用動作及其傳回的內容。

對話方塊會從名稱（例如`search-products`）衍生&#x200B;**[!UICONTROL 代碼識別碼]**。 識別碼會在建立後修正，且必須在應用程式內是唯一的。 使用處理常式資料夾的確切識別碼。

有用的說明很具體：

```text
Search the product catalog by category or keyword. Returns matching
products with their names, prices, categories, and image URLs.
```

避免模糊的描述，例如&#x200B;*取得產品資訊*。 LLM平台會使用說明來選擇動作。

在&#x200B;**[!UICONTROL 輸入引數]**&#x200B;下，為處理常式接受的每個值選取&#x200B;**[!UICONTROL 新增引數]**&#x200B;一次。 針對每個引數，輸入：

- **[!UICONTROL 引數名稱]** — 處理常式收到的金鑰。
- **[!UICONTROL 型別]** — 字串、數字、整數、布林值、物件或檔案。
- **[!UICONTROL 必要]** — 動作是否需要值。
- **[!UICONTROL 描述]** — 如何擷取值。

針對&#x200B;**搜尋產品**：

```text
category
  Type: String
  Required: No
  Description: Product category used to narrow the catalog.

query
  Type: String
  Required: No
  Description: Product name or search phrase.
```

使用穩定的引數名稱。 變更名稱也需要變更處理常式及其測試。

### 設定LLM設定

展開&#x200B;**[!UICONTROL LLM設定]**。 依預設，該區段會摺疊。

![建立新動作 — LLM設定包含註解、OpenAI中繼資料狀態文字及可見度](/help/assets/guide-create-action/action-llm-settings.png)

在&#x200B;**[!UICONTROL 註解]**&#x200B;下，只選取動作為True的提示：

- **[!UICONTROL 破壞性提示]** — 動作可以刪除或永久變更資料。
- **[!UICONTROL 等冪（相同的引數=沒有額外的效果）]** — 重複相同的要求會有相同的效果。
- **[!UICONTROL 開放世界提示]** — 動作與外部系統通訊。
- **[!UICONTROL 唯讀提示]** — 動作不會變更資料。

例如，產品搜尋通常是唯讀、等冪和開放世界。

在&#x200B;**[!UICONTROL OpenAI中繼資料]**&#x200B;底下，輸入動作執行時和完成時顯示的簡短訊息，每個訊息最多64個字元：

```text
Invoking status text: Searching products...
Invoked status text: Products found
```

在&#x200B;**[!UICONTROL 可見度]**&#x200B;下：

- **[!UICONTROL 公開給AI模型]**&#x200B;可讓模型選取動作。
- **[!UICONTROL 在應用程式表面顯示為Widget]**&#x200B;會顯示設定的Widget。

可見度不會選擇Widget型別。 若是純文字動作，請選取&#x200B;**[!UICONTROL LLM Widget詳細資料]** > **[!UICONTROL Widget型別]**&#x200B;下的&#x200B;**[!UICONTROL 無互動式UI]**。

### 設定應用程式分析 {#configure-analytics}

開啟&#x200B;**[!UICONTROL Application Insights]**。 **[!UICONTROL 依預設會選取「收集使用者意圖」]**：LLM平台會建立簡短、匿名化的摘要，說明使用者在執行動作時嘗試完成的內容。

如果您設定自己的[!DNL Adobe Analytics]或[!DNL Customer Journey Analytics]，使用者意向也會傳送至該處。 請參閱[設定Adobe Analytics和Customer Journey Analytics](/help/guides/analytics-setup.md)。

請檢閱核取方塊下方的指示，該指示可指導摘要。 將其限製為非敏感、匿名的目的，並在您的隱私權政策中說明您的資料收集。 指示最多可接受2,000個字元。 清除&#x200B;**[!UICONTROL 收集使用者意圖]**&#x200B;以不收集摘要。

![建立新動作 — Application Insights包含收集使用者意圖和預設指示](/help/assets/guide-create-action/action-analytics-user-intent.png)

如需完整的欄位定義，請參閱[動作和Widget欄位](/help/reference/reference-docs.md)。

## 設定Widget

開啟&#x200B;**[!UICONTROL LLM Widget詳細資料]**。 若是純文字動作，請選取&#x200B;**[!UICONTROL Widget型別]**&#x200B;下的&#x200B;**[!UICONTROL 無互動式UI]**，並略過其餘的Widget設定。

![建立新動作 — 已選取Edge Delivery Services區塊的LLM Widget詳細資料，範例範本URL](/help/assets/guide-create-action/widget-metadata.png)

在&#x200B;**[!UICONTROL Widget資訊]**&#x200B;下，設定：

- **[!UICONTROL Widget型別]** — 為互動式Widget選取&#x200B;**[!UICONTROL Edge Delivery Services區塊]**。
- **[!UICONTROL Widget網域]** — Widget的沙箱來源。 UI會根據應用程式提交和每個應用程式的唯一性來識別它；它與EDS頁面URL不同。
- **[!UICONTROL Widget說明]** — 在Widget呈現後，模型所顯示的內容，最多512個字元。

Widget說明與動作說明不同：

- **動作描述**&#x200B;可協助模型決定何時叫用動作。
- **Widget描述**&#x200B;對應至`_meta["openai/widgetDescription"]`並摘要呈現的元件所顯示的內容，減少重複的旁白。

[!DNL LLM Apps]將Widget說明套用為元件中繼資料。 請勿從處理常式傳回說明。

展開&#x200B;**[!UICONTROL 範本URL]**&#x200B;並輸入：

- **[!UICONTROL 指令碼URL]** — EDS Widget進入點。
- **[!UICONTROL Widget URL]** — 此動作的已發佈EDS頁面。

典型的URL為：

```text
Script URL:
https://main--<repo>--<owner>.aem.live/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.live/<widget-page>
```

在&#x200B;**[!UICONTROL CSP設定]**&#x200B;底下，僅新增資產和網路要求Widget需要的來源。 如果CSP不完整，載入外部資源的Widget可能不會呈現。

![建立新動作 — CSP設定包含資源、連線、框架、重新導向及基礎URI網域清單](/help/assets/guide-create-action/widget-csp.png)

如果Widget頁面尚未存在，暫時將範本URL保留空白。 在您[發佈Widget頁面](#publish-the-widget-page)後完成這些設定。

## 儲存動作

Select **[!UICONTROL 建立新動作]**。 此動作會顯示在具有&#x200B;**未部署**&#x200B;徽章的「動作」頁面上。

儲存會建立中繼資料，但動作仍需要處理常式。

當您重新開啟儲存的動作時，編輯器會顯示相同的標籤。 若要儲存稍後的編輯，請選取&#x200B;**[!UICONTROL 儲存變更]**。

## 實作處理常式

複製連結的處理常式存放庫並安裝其相依性：

```bash
npm install
```

建立：

```text
actions/
└── search-products/
    └── index.js
```

資料夾名稱必須符合動作編輯器中顯示的動作代碼識別碼。

如需完整的結果合約與處理常式 — Widget關係，請參閱[自訂產生的處理常式](/help/guides/customize-handler.md)。

### 處理常式合約

匯出非同步函式：

```javascript
module.exports = async (args) => {
  return {
    content: [
      { type: 'text', text: 'Response for the LLM platform.' }
    ],
    structuredContent: {
      // Data for the widget.
    }
  };
};
```

處理常式會接收UI中定義的引數。

### 傳回`content`

LLM平台讀取`content`做為文字遞補：

```javascript
content: [
  { type: 'text', text: 'Found 3 matching products.' }
]
```

一律傳回有用的`content`，即使動作具有Widget亦然。

### 傳回`structuredContent`

Widget會將`structuredContent`視為純物件：

```javascript
structuredContent: {
  products: [
    { id: 'P-100', name: 'Product A', price: '$20' }
  ],
  total: 1
}
```

形狀必須符合EDS區塊從`bridge.toolResult`讀取的內容。

### 連線API

將API呼叫保留在伺服器端處理常式。 此範例會呼叫公用產品API。 在名為`PRODUCT_API_ORIGIN`的[應用程式變數](/help/guides/app-variables.md)中設定API的HTTPS來源。 此範例接受以上定義的`query`和`category`引數、至少需要一個引數，而且不需要認證。

```javascript
const { getVariable } = require('@adobe/llm-apps-runtime');

module.exports = async ({ query = '', category = '' } = {}, extra) => {
  const normalizedQuery = typeof query === 'string' ? query.trim() : '';
  const normalizedCategory = typeof category === 'string' ? category.trim() : '';
  if (typeof query !== 'string' || typeof category !== 'string'
      || (!normalizedQuery && !normalizedCategory)
      || normalizedQuery.length > 200 || normalizedCategory.length > 100) {
    return {
      isError: true,
      content: [{ type: 'text', text: 'Enter a valid product search.' }],
      structuredContent: { products: [], total: 0 }
    };
  }

  const apiOrigin = getVariable(extra, 'PRODUCT_API_ORIGIN');
  if (!apiOrigin) {
    throw new Error('Product API configuration is unavailable.');
  }

  const origin = new URL(apiOrigin);
  if (origin.protocol !== 'https:') {
    throw new Error('Product API configuration must use HTTPS.');
  }

  const url = new URL('/v1/products', origin);
  if (normalizedQuery) {
    url.searchParams.set('query', normalizedQuery);
  }
  if (normalizedCategory) {
    url.searchParams.set('category', normalizedCategory);
  }

  const response = await fetch(url, {
    signal: AbortSignal.timeout(8000)
  });

  if (!response.ok) {
    throw new Error('Product service request failed.');
  }

  const payload = await response.json();
  if (!payload || !Array.isArray(payload.products)
      || !payload.products.every((product) =>
        product
        && typeof product.id === 'string'
        && typeof product.name === 'string'
        && typeof product.price === 'string')) {
    throw new Error('Product service returned an unexpected response.');
  }

  const products = payload.products.map((product) => ({
    id: product.id,
    name: product.name,
    price: product.price
  }));

  return {
    content: [
      { type: 'text', text: `Found ${products.length} matching products.` }
    ],
    structuredContent: {
      products,
      total: products.length
    }
  };
};
```

請勿將API認證放入原始程式碼、動作中繼資料、Widget JavaScript、記錄檔或面對使用者的錯誤中。 **[!UICONTROL 變數和密碼]** UI目前僅支援不敏感的變數，不支援密碼。 請勿將API權杖儲存在變數中。 如果您的上游API需要認證，請先安排核准的伺服器端認證機制，然後再進行連線。

對於生產程式碼，在將核准的欄位對應到`structuredContent`之前，請先驗證完整的上游回應。

## 新增處理常式測試

建立比對測試：

```text
test/
└── actions/
    └── search-products.test.js
```

至少測試：

- 有效的輸入。
- 輸入遺失或無效。
- 空白的結果。
- API逾時或失敗。
- API資料格式錯誤。
- Widget預期的`structuredContent`形狀。

執行：

```bash
npm test
```

如需專案配置與本機MCP測試，請參閱[本機處理常式開發與測試](/help/reference/development.md)。

## 在本機測試動作

執行：

```bash
npm run dev:local
```

如果沒有本機`actions.json`，伺服器會以最少的中繼資料發現處理常式，而且沒有輸入結構描述驗證。

使用MCP檢查工具或`curl`來：

1. 列出已註冊的動作。
2. 使用代表性引數呼叫新動作。
3. 驗證`content`和`structuredContent`。
4. 測試無效和空白的請求。

## 建立Widget區塊 {#build-the-widget-block}

略過本節，進行純文字動作。

Widget是EDS存放庫中的Edge Delivery Services區塊。 在動作的程式碼識別碼後面命名區塊資料夾：

```text
blocks/
└── search-products/
    ├── search-products.js
    └── search-products.css
```

Widget頁面會載入使用此名稱的區塊，因此名稱必須完全相符。

區塊會匯出標準EDS `decorate`函式。 在LLM平台中，Widget指令碼`aem-embed.js`會傳遞橋接器作為第二個引數，而區塊會從`bridge.toolResult`讀取處理常式結果：

```javascript
// Sample data with the same shape as the handler's structuredContent.
const PREVIEW_RESULT = {
  products: [{ id: 'P-100', name: 'Product A', price: '$20' }],
  total: 1
};

function render(block, data, isError) {
  const products = Array.isArray(data?.products) ? data.products : [];
  if (isError || products.length === 0) {
    const message = document.createElement('p');
    message.textContent = isError ? 'Product search is unavailable.' : 'No matching products were found.';
    block.replaceChildren(message);
    return;
  }
  const list = document.createElement('ul');
  products.forEach((product) => {
    const item = document.createElement('li');
    item.textContent = `${product.name} – ${product.price}`;
    list.append(item);
  });
  block.replaceChildren(list);
}

export default async function decorate(block, bridge) {
  const live = bridge?.isConnected && bridge.hostContext?.preview !== true;
  if (!live) {
    render(block, PREVIEW_RESULT, false);
    return;
  }
  const result = await bridge.toolResult;
  render(block, result?.structuredContent, result?.isError);
  bridge.autoResize(block);
}
```

請遵循下列規則：

- 讀取處理常式在`structuredContent`中傳回的相同屬性名稱。 處理常式會在這裡傳回`products`和`total`。
- 將`PREVIEW_RESULT`保留在處理常式實際結果的相同形狀。 未連線LLM平台時，預覽會顯示該專案。
- 使用橋接器前請先檢查`bridge?.isConnected`。 直接EDS頁面檢視沒有連線的橋接器，`toolResult`永遠不會在沒有橋接器的情況下解析。
- 顯示空白和錯誤狀態，而非空白Widget。
- 使用安全DOM API （例如`textContent`）轉譯外部值。 請勿將外部資料串連至HTML。
- 將區塊的CSS範圍設定為區塊類別，例如`.search-products`。

若要預覽區塊及其範例資料，請在EDS存放庫中啟動本機EDS伺服器：

```bash
npx -y @adobe/aem-cli up
```

然後開啟`http://localhost:3000/tools/widget-preview.html?block=search-products`。 產生的EDS專案包含此預覽頁面，不需要內容頁面。

如需完整Bridge API （例如主機樣式、後續訊息和呼叫其他動作），請參閱[自訂產生的Widget](/help/guides/widgets.md)。

## 發佈Widget頁面 {#publish-the-widget-page}

略過本節，進行純文字動作。

1. 提交區塊並推送至EDS存放庫。 合併至`main`分支會發佈區塊代碼。
1. 在您的EDS內容來源中，建立Widget的頁面。 產生的動作使用路徑`/eds-widgets/<code-identifier>-demo`，例如`/eds-widgets/search-products-demo`。
1. 新增一個表格至頁面。 其單一標題儲存格為區塊名稱，即為程式碼識別碼：

   | search-product |
   |---|
   |   |

1. 預覽和發佈頁面。
1. 確認將`.plain.html`附加至頁面URL會傳回該頁面，且該頁面包含`search-products`區塊。

然後在[!DNL LLM Apps]中開啟動作，並選取&#x200B;**[!UICONTROL LLM Widget詳細資料]**。 在&#x200B;**[!UICONTROL 範本URL]**&#x200B;下，輸入：

```text
Script URL:
https://main--<repo>--<owner>.aem.page/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
```

使用EDS網站提供頁面的來源。 EDS網站名稱可與GitHub存放庫和擁有者名稱不同。 將該來源新增至&#x200B;**[!UICONTROL CSP組態]**&#x200B;連線和資源網域，加上Widget從其中載入的任何其他來源。 Select **[!UICONTROL 儲存變更]**。

儲存的Widget設定會在下次部署時生效。

## 部署和測試 {#deploy-and-test}

1. 認可並推送處理常式變更。 若為Widget動作，請確認區塊已合並且已發佈Widget頁面。
2. [將應用程式](/help/guides/deploy-your-app.md)部署到Stage。
3. 在[ChatGPT](/help/guides/test-in-chatgpt.md)或[Claude](/help/guides/test-in-claude.md)中測試應用程式。
4. 使用符合動作的提示和不呼叫動作的無關提示來驗證動作選擇。
5. 中繼成功後，請部署至生產環境。

如果中繼資料不存在相符的處理常式，部署會使用預設的Stub註冊動作。 在讓使用者能夠使用動作之前，請新增處理常式。
