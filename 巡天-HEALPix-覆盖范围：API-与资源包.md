本文面向需要按指定 HEALPix 阶数绘制或比较一个或多个巡天公开天空覆盖范围的前端开发者。

API 和资源包返回的 cells 是由 **Assets 已发布 MOC 投影得到的覆盖范围**。它们描述哪些天空区域被覆盖，不是 Tile、brick、CCD、观测记录或文件清单。绘制覆盖范围不需要调用原生分块索引或反查 API。

## API 地址与访问方式

Assets 公共 API 的基础地址：

```text
https://astro.assets.72602.space
```

下文所述的覆盖列表、目录和资源包接口均公开访问，不需要 API key。API 文档和 OpenAPI 描述分别见 `/api-docs/` 和 `/api/v1/openapi.json`。

**浏览器跨域（CORS）：** 当前 Assets API 不会向任意来源返回 `Access-Control-Allow-Origin`。如果前端部署在其他域名，浏览器 JavaScript 不能直接调用这些接口，除非 Assets 服务端已允许该来源。可使用同源后端代理，或由服务运维方配置明确的 CORS allowlist。服务端到服务端请求不受浏览器 CORS 限制。

## API：按阶数获取巡天覆盖

```http
GET /api/v1/coverage/surveys/{surveyId}/healpix?order=8&pageSize=1000
```

调用示例：

```bash
curl --get 'https://astro.assets.72602.space/api/v1/coverage/surveys/desi/healpix' \
  --data-urlencode 'order=8' \
  --data-urlencode 'pageSize=1000'
```

默认情况下，API 会合并该巡天所有已发布 MOC 的覆盖范围。需要缩小范围时，可使用逗号分隔的 `releaseId` 和/或 `productId` 查询参数：

```text
?order=8&pageSize=1000&releaseId=desi-dr1&productId=<published-product-id>
```

`surveyId` 可通过 `GET /api/v1/surveys` 获取。图层、release、product 和阶数元数据可从 `GET /api/v1/coverage/catalog` 及响应中的 `layers[]` 查看。

| 参数 | 含义 |
| --- | --- |
| `order` | 请求的 HEALPix 阶数，整数 0–13。`nside = 2^order`。 |
| `pageSize` | 每页 cell 数，范围 1–10,000，默认 1,000。 |
| `releaseId` | 可选；逗号分隔的已发布 release ID。 |
| `productId` | 可选；逗号分隔的已发布 product ID。 |
| `cursor` | 上一页响应中的 `page.nextCursor`。 |
| `revision` | 使用上一页响应中的 `revision` 固定分页版本。 |

响应包含 `coordinateFrame: "ICRS"`、`ordering: "NESTED"`、请求的 `order` 和 `nside`、参与计算的 MOC `layers[]`、`pixels[]`、`total`、`precision`、`availableOrders`、`revision` 及分页信息。`pixels[]` 是所选 MOC 并集对应的、已排序且无重复的 NESTED HEALPix cell ID。`total` 是所有分页中唯一 cell 的总数。

巡天整体并集使用 `pixels[]`。只有在前端需要分别展示每个图层的覆盖范围时，才使用该阶数响应中的各个 `layers[]` 条目。

### 分页示例

每一页都必须使用相同的巡天、阶数、筛选条件和 page size。后续页应原样带回 `cursor` 和 `revision`。将每页的 `pixels[]` 追加起来；这些页面属于同一个固定查询结果。

```js
async function forEachCoveragePage({
  baseUrl,
  surveyId,
  order,
  pageSize = 10000,
  releaseIds = [],
  productIds = [],
}, onPage) {
  let cursor;
  let revision;

  while (true) {
    const url = new URL(
      `/api/v1/coverage/surveys/${encodeURIComponent(surveyId)}/healpix`,
      baseUrl,
    );
    url.searchParams.set("order", String(order));
    url.searchParams.set("pageSize", String(pageSize));
    if (releaseIds.length) url.searchParams.set("releaseId", releaseIds.join(","));
    if (productIds.length) url.searchParams.set("productId", productIds.join(","));
    if (cursor) {
      url.searchParams.set("cursor", cursor);
      url.searchParams.set("revision", revision);
    }

    const response = await fetch(url);
    const page = await response.json();
    if (!response.ok) {
      throw new Error(`Assets 返回 HTTP ${response.status}: ${page.error ?? "coverage request failed"}`);
    }

    revision ??= page.revision;
    await onPage(page);
    if (!page.page.hasMore) return;
    cursor = page.page.nextCursor;
  }
}

await forEachCoveragePage(
  {
    baseUrl: "https://astro.assets.72602.space",
    surveyId: "desi",
    order: 8,
    productIds: ["<published-product-id>"],
  },
  (page) => renderHealpixCells(page.pixels, page.order, page.ordering),
);
```

不要合并不同 `revision` 的页面。如果续页请求返回 `409`，应从第一页重新获取。`page.hasMore: false` 只表示本次所选 cell 列表已经读完，不代表该巡天的来源库存完整。

## 选择阶数并理解精度

`availableOrders` 表示所有选定 MOC 共同支持的阶数范围，不表示每个 MOC 实际存储的阶数清单。请求阶数高于任一选定 MOC 的原生最高阶数时，API 会返回 `422`；Assets 不会从较粗的概览数据伪造更细的 cells。请查看 `unsupportedLayers` 和 `availableOrders`，降低请求阶数，或通过 `releaseId`、`productId` 缩小选择范围。

`projection: "inclusive-native-moc"` 表示每个返回 cell 在请求阶数投影后与至少一个选定 MOC 相交。`precision: "estimated"` 表示请求阶数低于至少一个选定 MOC 的原生最高阶；`precision: "native-moc"` 表示请求阶数等于所有选定 MOC 的原生最高阶。较低阶 cell 适合概览和比较，不应被描述成更精细的覆盖范围。

## 资源包：下载固定阶数的快照

如果运行时分页请求不方便，可以使用版本化、可下载的资源包快照。资源包目录会列出当前包、不可变下载地址和哈希：

```http
GET /api/v1/resource-packages/catalog.json
GET /api/v1/resource-packages/{packageId}/versions/{version}/download
```

在 `packages[]` 中找到 `surveyId` 匹配且未隐藏、未弃用的条目，并将其 `archiveUrl` 解析为相对于 Assets 基础地址的 URL。解压前，先按目录条目核对 ZIP 文件大小和 SHA-256。然后读取 `resource-package.json`，核对其中的 `schemaVersion`、`id`、`version` 和 `surveyId`；再根据其 `files[]` 和 `layers[]` 记录核对包内文件的大小与 SHA-256。

当前 Resource Package v3 固定包含以下 HEALPix 文件：

```text
healpix/order4.json
healpix/order8.json
```

每个文件包含一个请求阶数、逐图层的 `layers[].cells[]`，以及巡天整体并集 `surveyUnion.cells[]`。逐图层条目保留 release/product 身份及精度、完整性说明。无法提供该阶数的图层会记录在 `surveyUnion.omittedLayers[]` 中。文件存在不代表 cell 列表非空：例如，如果包中所有 MOC 的原生最高阶低于 8，order-8 文件的并集就可能为空。

资源包目前只预计算 O4 和 O8。其他阶数请使用 API。资源包由已发布 MOC 生成，不是原生分块索引的导出文件。

## 如何选择接口

| 需求 | 使用方式 |
| --- | --- |
| 在运行时选择阶数，包括 O4/O8 以外的阶数 | 巡天 HEALPix API |
| 使用固定版本、可下载的 O4 或 O8 快照 | Resource Package v3 |
| 展示真实 Tile/brick/observation 身份或来源访问链接 | 这是单独的原生分块反查流程；绘制覆盖范围不需要它 |

巡天 HEALPix API 和资源包只提供已发布覆盖范围的 cell 列表，不会公开原生分块库存，也不会获取或下载科学影像。
