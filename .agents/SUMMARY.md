# Implementation Summary

- **Blue Ocean Theme (`src/themes/blue-ocean.css`)**:
  - Added `blue-ocean` theme inspired by the LintasCloud UI (royal blue `#2563eb`, deep navy headings `#0f172a`, crisp `#f8fafc` background, `#ffffff` surfaces, and `#e2e8f0` borders).

- **Brand Logo via `info.x-logo` (`src/index.html`)**:
  - Updated `parseOpenApiSpec()` and `renderHeader()` (`#header-brand-icon`) to render `info["x-logo"]` (`url`, `altText`, `backgroundColor`, or string URL/data URI), falling back to the default `zap` icon when omitted.

- **OS System Font Stack (`src/index.html`)**:
  - Removed Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`) `<link>` tags and switched `tailwind.config` `fontFamily` (`sans` and `mono`) to native OS system fonts.

- **Static Tailwind CSS Bundling (`build.sh`, `src/index.html`)**:
  - Wrapped Tailwind CDN + `tailwind.config` in `<!-- __TAILWIND_START__ -->` / `<!-- __TAILWIND_END__ -->` markers in `src/index.html`.
  - Added `--bundle-tailwind` flag to `build.sh`: extracts `tailwind.config`, compiles purged/minified static CSS via `tailwindcss` (or `npx tailwindcss@3`), and inlines `<style id="tailwind-bundled">` in `build/index.html` without `cdn.tailwindcss.com`.

- **Live Client `API_BASE_URL` Variable Lock (`src/index.html`)**:
  - Added `hasApiBaseUrlVariable()` and `getActiveServerUrl()` helpers.
  - When `API_BASE_URL` variable is set (non-empty), `#live-server-url-input` is locked (`readonly`) to `{API_BASE_URL}` and cannot be overwritten, while `executeLiveRequest()`, `renderCodeSnippet()`, and copy snippets resolve `{API_BASE_URL}` to the variable value.

- **Live Client Editable Method & Path (`src/index.html`)**:
  - Added `state.liveMethod` and `state.livePath` (persisted per endpoint in `endpointSessionState`) with `getActiveLiveMethod()` and `getActiveLivePath()` helpers.
  - Placed **Server URL** on row 1 and side-by-side **HTTP Method + Path** (`#live-method-select` + `#live-path-input` with **Reset** button `#btn-reset-live-path`) on row 2 in `renderInteractiveClient()`, defaulting to the active endpoint's method and path (e.g. `GET /v1/healthz`).
  - Changing method to `POST`/`PUT`/`PATCH` automatically activates the Request Body (JSON) editor and `Content-Type: application/json` (even on `GET` endpoints), while `GET`/`HEAD` omits body.
  - Synced live method/path overrides across `executeLiveRequest()`, all 4 code generators (`generateCodeForLang()` + `?`/`&` query joining), and `#live-client-endpoint-badge` in `updateFullscreenUI()`.

- **Table Word-Wrap Fix (`src/index.html`)**:
  - Removed `break-all` character wrapping from Parameters (`renderParametersTable()`), Request Body Schema (`renderRequestBodySection()`), and Live Response (`formatTableCellHtml()`, `buildTableRowsHtml()`) tables.
  - Identifier, type, and example/scalar cells now use `whitespace-nowrap` (with horizontal scroll via `overflow-x-auto`) and description cells use `whitespace-normal` so words never split mid-character.

- **Persistent Editable Headers in Live Client (`src/index.html`)**:
  - Added `state.customHeaders` persisted to `localStorage` under `openapi_viewer_headers` (`loadHeadersFromStorage()`, `saveHeadersToStorage()`, `getDefaultCustomHeaders()` defaulting to `Accept: application/json` and `Authorization: Bearer {API_TOKEN}`).
  - Added inline **Headers** editor (`#live-headers-section`, `#live-headers-rows`) in `renderInteractiveClient()` allowing users to add (`#btn-add-live-header`), edit name/value (with `{VARIABLE}` support), toggle enable/disable, delete (`.btn-remove-live-header`), or reset (`#btn-reset-live-headers`) headers in place without losing input focus.
  - Added unified `getEffectiveRequestHeaders()` shared by `executeLiveRequest()` and all 4 code generators (`generateFetchCode`, `generateCurlCode`, `generatePhpCode`, `generateGolangCode`), syncing edits in real time while still skipping default `Bearer {API_TOKEN}` on `security: []` endpoints and auto-applying `Content-Type` unless overridden.

- **OpenAPI `security` Resolution (`src/index.html`)**:
  - Updated `parseOpenApiSpec()` to parse global `security`, operation-level `op.security` overrides (including `security: []` / `[{}]`), and `components.securitySchemes` / `securityDefinitions`, setting `endpoint.requiresAuth` per endpoint (preserving Bearer fallback only for specs with zero security definitions).
  - Updated `executeLiveRequest()` and all 4 code generators (`generateFetchCode`, `generateCurlCode`, `generatePhpCode`, `generateGolangCode`) to omit the `Authorization` header when `endpoint.requiresAuth === false`.
  - Added a `No Auth` indicator badge in `renderDetails()` and the Live Client Variables bar for public (`security: []`) endpoints.

- **Live Response Table View (`src/index.html`)**:
  - Added `JSON | Table` view switcher (`#try-response-view-switcher`) in the Live Response header, persisted via `state.liveResponseView`.
  - Implemented `extractTableDataset()` supporting arrays of objects, wrapped REST responses (auto-detecting `data`/`items`/`results`/etc. with sibling metadata chips), and single objects (2-column `Key | Value`) with dot-notation flattening up to 2 levels.
  - Added row filtering (`#try-response-table-filter`), 3-state column sorting (`asc` -> `desc` -> default via `sortTableRows()` with `null`/`undefined` always last), sorted/filtered CSV copy (`#btn-copy-resp-csv`), click-to-copy cell values, XSS HTML escaping, and fullscreen height adaptation (`lg:max-h-[calc(100vh-17rem)]`).
  - Added multi-level nested data drill-down via `state.liveResponseTableStack`, `openNestedTable()`, `closeNestedTable()`, and `buildNestedHeaderBarHtml()`: clicking any nested object/array badge (`[N items]` / `{N keys}`, `.try-table-nested-btn` / `[data-nested-idx]`) renders that item as a table with breadcrumbs (`.try-table-breadcrumb-btn`) and a **Close** button (`#btn-close-nested-table`) that restores the main table along with its filter and sort state.

- **Live Client Fullscreen Toggle (`src/index.html`)**:
  - Added `toggleCodePanelFullscreen()` and `updateFullscreenUI()` controlled by `#btn-fullscreen-code-panel` (panel header) and `Esc`.
  - When enabled on desktop, automatically hides `#sidebar-container` and `#docs-container`, expands `#code-container` (`flex-1 w-full`), displays the active endpoint badge (`#live-client-endpoint-badge`), and switches Live Client request/response to a side-by-side layout where the response panel (`lg:flex-1`, ~64-66%) is wider than the request form (`lg:w-[36%] xl:w-[34%]`).
  - Restores previous `sidebarCollapsed` and `codePanelCollapsed` states on exit, and exits fullscreen automatically when collapsing the panel or opening a custom page.

- **Client-Side YAML Parser in Viewer (`src/index.html`)**:
  - Added `js-yaml` (`4.1.0`) CDN in [src/index.html](file:///Users/rioastamal/Projects/openapi-swagger-viewer/src/index.html) and updated local upload (`accept=".json,.yaml,.yml"`) and remote URL fetch handlers to use `parseSpecText()`.
  - Added `normalizeParsedSpec()` (converts YAML `Date` objects to ISO strings and stringifies non-string keys) and hardened `parseOpenApiSpec()` to accept numeric YAML `openapi`/`swagger` versions (e.g. unquoted `swagger: 2.0`).
  - Rejects empty, multi-document, or non-object YAML inputs with clear error alerts.

- **YAML Specification Support in `build.sh`**:
  - Added `.yaml`/`.yml` (and fallback non-JSON content) detection, validation, and JSON conversion in [build.sh](file:///Users/rioastamal/Projects/openapi-swagger-viewer/build.sh) compatible with macOS Bash 3.2 and Linux.
  - Fallback converter chain: `python3` (`PyYAML`) -> `ruby` (built-in `Psych` + `JSON`) -> `yq` -> `node` (`js-yaml`/`yaml`).
  - Validates YAML syntax, rejects empty/multi-document/non-object roots, resolves anchors/merge keys (`<<: *alias`), normalizes `Date`/`Time` and non-string keys, coerces numeric `openapi`/`swagger` versions to strings, escapes `</script` sequences, and supports `--minify`.
  - Made `--spec-file` optional for building a standalone generic viewer (`EMBEDDED_OPENAPI_SPEC = null`), rejecting omission only when both `--disable-load-url` and `--disable-upload` are set.

- **Path-level `x-page` Documentation Support**:
  - Revoked the tag description `page:` prefix parsing.
  - Added support for optional `x-page` (or `x-pages`) on each path definition in `paths[pathStr]`.
  - Contains `title`, `icon`, and `content`.
  - Rendered in the sidebar navigation directly before the endpoint operations of that path (e.g. renders `"Pets Overview"` before `"GET /pets"`).
  - Uses the specified `icon` (defaulting to `info`).
  - Clicking the item opens the page in the main documentation view rendered with Markdown, GFM alerts, code blocks, and diagrams, identically to top-level `x-pages`.

- **Live Client Server URL Override**:
  - Added a **Server URL** input field at the top of the **Live Client (Try It)** tool in [src/index.html](file:///Users/rioastamal/Projects/openapi-swagger-viewer/src/index.html).
  - Pre-populated with the specification's default `baseUrl` (or custom `--server-url`).
  - Allows users to interactively override the server base URL (e.g. testing against local `http://localhost:8080`, staging, or alternative gateways).
  - Automatically updates the live requests executed by `executeLiveRequest` as well as the multi-language code snippets and copy snippets in real time.

- **Collapsible Navigation Sidebar & Persistent Live Client Arrow (Desktop Only)**:
  - **Navigation Sidebar Toggle Inside Sidebar**: Placed the collapse button (`#btn-toggle-sidebar`) inside the sidebar container directly above the filter/search box, showing `< Endpoints and Guides` (with a `chevron-left` icon). Hidden on mobile (`hidden lg:flex`).
  - **Docked Navigation Expand Arrow**: When the sidebar is collapsed on desktop, a docked toggle button (`#btn-expand-sidebar`) with `chevron-right` appears on the left side of the documentation view to quickly bring back the navigation. Hidden on mobile (`hidden lg:flex`).
  - **Persistent Live Client Arrow**: In the Live Client / Code panel header, a collapse arrow (`#btn-toggle-code-panel`, `chevron-right`) collapses the panel on desktop (`hidden lg:inline-flex`). When collapsed, a docked button (`#btn-expand-code-panel`, `chevron-left`) stays anchored on the right edge of the documentation container on desktop (`hidden lg:flex`) to restore the panel on demand. Mobile screens use native drawer navigation and mobile tabs.

- **Empty Initial Value for Live Client Parameters**:
  - Updated parameter initialization in [src/index.html](file:///Users/rioastamal/Projects/openapi-swagger-viewer/src/index.html) so parameters without an explicit `example`, `default`, or `enum` are initialized to empty string (`""`) rather than pre-filling `"sample_value"`.
  - Preserves the placeholder text (`placeholder="${p.example !== undefined ? p.example : p.type}"`) so users see guidance without having to manually backspace or clear pre-filled dummy strings.

- **GitHub-Flavored Markdown (GFM) Alert Box Support**:
  - Upgraded `renderMarkdown()` in [src/index.html](file:///Users/rioastamal/Projects/openapi-swagger-viewer/src/index.html) to support multi-line GFM alert callouts.
  - Alert types supported:
    - `> [!NOTE]` / `> [!INFO]`: Blue accent banner with `info` icon.
    - `> [!TIP]`: Emerald green accent banner with `lightbulb` icon.
    - `> [!IMPORTANT]`: Violet accent banner with `alert-circle` icon.
    - `> [!WARNING]`: Amber/orange accent banner with `alert-triangle` icon.
    - `> [!CAUTION]`: Rose/red accent banner with `shield-alert` icon.
  - Standard blockquotes (`> text`) without `[!TYPE]` are rendered as styled neutral quote callouts.
  - Inline formatting (backticks code, bold, italic, links) inside alert boxes is properly preserved and rendered.
  - Fully supports both light and dark themes.

- **Masked Authorization Input with Eye Toggle**:
  - Masked the API authorization token inputs (`type="password"`) by default in both the **API Authorization Modal** and the **Live Client (Try It)** input.
  - Added an eye/eye-off toggle icon button to each input allowing users to securely preview or hide their token as plaintext on demand.

- **Server URL Override Option (`--server-url`)**:
  - Added `--server-url <url>` option to [build.sh](file:///Users/rioastamal/Projects/openapi-swagger-viewer/build.sh) allowing users to override the API server/base URL defined in OpenAPI 3.x (`servers[0].url`) or Swagger 2.0 (`host`/`basePath`/`schemes`).
  - Injected via `// __EMBEDDED_SERVER_URL_START__` / `// __EMBEDDED_SERVER_URL_END__` markers into `EMBEDDED_SERVER_URL` in [src/index.html](file:///Users/rioastamal/Projects/openapi-swagger-viewer/src/index.html).
  - When specified, `parseOpenApiSpec` prioritizes `EMBEDDED_SERVER_URL` across documentation headers, code snippet generators (`curl`, `javascript`, `php`, `golang`), and live browser request execution.

- **Header Simplification**:
  - Removed the `OpenAPI 3.x` / `OAS 3.0` specification type badge (`#header-spec-type`) from the header toolbar in both [src/index.html](file:///Users/rioastamal/Projects/openapi-swagger-viewer/src/index.html) and [build/index.html](file:///Users/rioastamal/Projects/openapi-swagger-viewer/build/index.html).

- **Separated JSON Spec & Viewer**:
  - Decoupled specification from `src/index.html` using markers (`// __EMBEDDED_SPEC_START__` / `// __EMBEDDED_SPEC_END__`).
  - Added clean empty-state view for direct browser preview.
  - Reduced `src/index.html` from ~321 KB down to ~144 KB.

- **Authorization Token Management (`Authorization: Bearer <API_TOKEN>`)**:
  - Added dedicated **Authorize** button in top header navbar and **Authorization** field in the interactive Try It panel.
  - Features a modal dialog allowing users to enter, save, or clear their Bearer Token / API Key.
  - Automatically persists the token to `localStorage` (`openapi_viewer_api_token`).
  - Code generators for **cURL**, **JavaScript (Fetch)**, **PHP**, and **Golang** now include `Authorization: Bearer <API_TOKEN>` (or `YOUR_API_TOKEN` fallback if empty).
  - The interactive client runner (`executeLiveRequest`) automatically includes the `Authorization` header on live browser fetch requests.
  - Fixed focus loss bug on keystroke in the Authorization input box by preventing DOM re-renders of the input container while typing.

- **Custom Documentation Pages (`x-pages`)**:
  - Added support for custom non-endpoint documentation pages via OpenAPI top-level `x-pages` or `info["x-pages"]`.
  - Schema: each page has `id`, `title`, `icon` (Lucide icon name), and `content` (Markdown string with fenced code blocks).
  - Sidebar: renders an **Overview & Guides** section above endpoints with search filtering.
  - Reader View: displays full-width formatted Markdown documentation with syntax-highlighted code blocks, blockquotes, and lists.
  - Added rich example pages ("Introduction" and "Registration & Authentication") in `examples/petstore.json`.

- **Theme Extraction & Modular Architecture**:
  - Extracted theme styling into dedicated CSS file `src/themes/default.css`.
  - Uses CSS custom properties (`--theme-brand-accent`, `--theme-bg-body`, `--theme-text-main`, `--theme-border`) for easy app branding customization.
  - In `src/index.html`, linked via `<link rel="stylesheet" href="themes/default.css">` wrapped by `<!-- __THEME_START__ -->` / `<!-- __THEME_END__ -->`.

- **Build Script (`build.sh`)**:
  - Standalone Bash script supporting macOS Bash 3.2 and Linux.
  - Standard invocation always includes: `bash build.sh --spec-file <PATH> --disable-upload --disable-load-url`.
  - Flags: `-s`/`--spec-file`, `-o`/`--output`, `-t`/`--template`, `--theme`, `--server-url`, `-m`/`--minify`, `--disable-load-url`, `--disable-upload`, `-h`/`--help`.
