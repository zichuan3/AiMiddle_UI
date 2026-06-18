# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`yudao-ui-admin-vue3` is the frontend for the 芋道 (Yudao) rapid development platform — a Vue 3 admin/console that pairs with the Yudao Spring Boot/Cloud backend (https://doc.iocoder.cn). This fork has been **stripped of 9 business modules** (bpm, pay, mall, member, crm, erp, wms, mes, iot) to focus the codebase on **"AiMiddelPlateForm"** — a custom AI middle-platform built on top of Yudao's `ai/` module. See `src/api/ai/` and `src/views/ai/` for the custom module; everything else tracks Yudao layout & conventions.

### Active business modules

`system/` · `infra/` · `ai/` · `report/` · `mp/` · `im/` · `login/` · `Profile` · `Home` · `Error` · `Redirect` · `IFrame`

### Removed business modules (do not re-add references to these)

`bpm/` · `pay/` · `mall/` · `member/` · `crm/` · `erp/` · `wms/` · `mes/` · `iot/`

Their directories, dict constants, router blocks, store subdirs, dedicated components (`bpmnProcessDesigner` / `SimpleProcessDesignerV2` / `DiyEditor` / `MagicCubeEditor` / `AppLinkInput`), and 9 npm dependencies (`bpmn-js*`, `camunda-bpmn-moddle`, `diagram-js`, `min-dash`, `snabbdom`, `vue3-print-nb`, `dhtmlx-gantt`) have all been removed.

## Environment

- **Required**: Node.js ≥ 20.19.0, pnpm ≥ 8.6.0 (pnpm is mandatory — do not use npm/yarn).
- **Engines**: declared in `package.json` `engines.node` / `engines.pnpm`.

## Common Commands

All commands run from the repo root. Mode flags (e.g. `--mode dev`) map to `.env.<name>` files.

```bash
# Install
pnpm i

# Dev server (uses .env.local)
pnpm dev                 # vite --mode env.local

# Other dev modes (see .env.dev / .env.test / .env.stage / .env.prod)
pnpm dev-server          # vite --mode dev
pnpm serve:dev           # vite preview --mode dev
pnpm serve:prod          # vite preview --mode prod

# Type-check only (requires auto-imports.d.ts to exist — see "Gotchas")
pnpm ts:check            # vue-tsc --noEmit

# Build (each mode also creates a gzip copy of assets > 10KB)
pnpm build:local
pnpm build:dev
pnpm build:test
pnpm build:stage
pnpm build:prod

# Preview a production build locally
pnpm preview

# Lint / format
pnpm lint:eslint         # eslint --fix ./src
pnpm lint:format         # prettier --write on src/**/*.{js,ts,json,tsx,css,less,scss,vue,html,md}
pnpm lint:style          # stylelint --fix on src/**/*.{vue,less,postcss,css,scss}
pnpm lint:lint-staged    # lint-staged -c (pre-commit hook)

# Cleanup
pnpm clean               # rimraf node_modules
pnpm clean:cache         # rimraf node_modules/.cache
```

There is no test runner wired up (`package.json` has no `test` script) — verification is type-check + build + manual smoke.

## High-Level Architecture

### Boot order (`src/main.ts`)

`setupAll()` runs in this order — plugins are setup top-to-bottom:

1. UnoCSS (`@/plugins/unocss`) — atomic CSS first.
2. SVG icons (`@/plugins/svgIcon`) — registers `icon-[dir]-[name]` symbol IDs from `src/assets/svgs`.
3. i18n (`@/plugins/vueI18n`) — must be awaited before router; uses `src/locales/{zh-CN,en}.ts`.
4. Pinia store (`@/store`) — `createPinia()` + `pinia-plugin-persistedstate`.
5. Global components (`@/components/index.ts → setupGlobCom`).
6. Element Plus (`@/plugins/elementPlus`).
7. FormCreate (`@/plugins/formCreate`).
8. Router (`@/router`) — guards fire from `src/permission.ts` (imported as a side-effect).
9. Directives: `setupAuth` (button/element permission) and `setupMountedFocus` (`@/directives`).
10. `app.use(VueDOMPurifyHTML)` — sanitization for `v-html`, used heavily by AI markdown rendering.
11. Mount.

A global `vite:preloadError` listener auto-reloads the page when a chunk hash drifts (typical after a rebuild during dev).

> Note: `vue3-print-nb` and the `setupWangEditorPlugin` (BPM print template) were removed along with the BPM module — see `git log` for the cleanup commit.

### Routing (`src/router`)

Two-layer routing:

- **Static routes** in `src/router/modules/remaining.ts` (380 lines) — login/sso/social-login, 404/403/500, profile, notify-message, dict-data, codegen-edit, job-log, `/ai/*` (8 children), `/im/home/{conversation,contact}`, and a catch-all 404. These exist up-front.
- **Dynamic routes** come from the backend menu API. On first authenticated navigation, `src/permission.ts`:
  1. Loads user info + roles + permissions via `useUserStore.setUserInfoAction()`.
  2. Calls `usePermissionStore.generateRoutes()` which reads the cached `ROLE_ROUTERS` and runs them through `generateRoute()` in `src/utils/routerHelper.ts` to map `component` strings to `import.meta.glob('../views/**/*.{vue,tsx}')` modules.
  3. Appends a catch-all 404 route and `router.addRoute()`s each one.
  4. Honors `redirect` query param from the unauthenticated → authenticated bounce.

Route meta fields used by sidebar/breadcrumb/tabs logic: `hidden`, `alwaysShow`, `title`, `icon`, `noCache`, `breadcrumb`, `affix`, `noTagsView`, `activeMenu`, `followAuth`, `canTo`, `link`, `iframeSrc`, `query`, `params`, `hash`. See the comment block at the top of `remaining.ts` for the full schema.

### State management (`src/store`)

Pinia stores under `src/store/modules/`:

- `user.ts` — current user, roles, permissions (Set), `isSetUser` flag; caches `wsCache.get(USER)` so reloads skip `getInfo()`. Persistence of `USER`/`ROLE_ROUTERS` lives in `web-storage-cache`, not in pinia-plugin-persistedstate (most stores set `persist: false`).
- `permission.ts` — backend menu → router tree, tab-menu routers.
- `dict.ts` — global dict types loaded once per session via `setDictMap()`.
- `app.ts` — sidebar collapse, layout mode (`classic`/`topLeft`/`top`/`cutMenu`), mobile flag.
- `tagsView.ts` — visited tab list.
- `locale.ts`, `lock.ts` — i18n + screen lock.

Always use the `useXxxStoreWithOut()` export when calling outside a setup() (e.g. inside `permission.ts`).

### HTTP layer (`src/config/axios`)

- `config.ts` — `base_url = VITE_BASE_URL + VITE_API_URL`, success code `200`, timeout `30s`.
- `service.ts` — Axios instance. Interceptors handle:
  - `Authorization: Bearer <token>` injection (skipped for `/login`, `/refresh-token` whitelist and when `headers.isToken === false`).
  - `tenant-id` / `visit-tenant-id` headers when `VITE_APP_TENANT_ENABLE === 'true'`.
  - Request encryption via `ApiEncrypt` when `headers.isEncrypt` is set (and `!isEncrypted`).
  - Response decryption when the encrypt header is `true`.
  - **Token refresh**: a single-flight refresh on 401. While refreshing, other 401s queue in `requestList`; the original request is retried with the new token. Refresh failure or missing refresh token → `handleAuthorized()` shows a re-login dialog, calls `resetRouter()` + `removeToken()` + `deleteUserCache()`, and reloads the page.
  - Special error codes: `500` → toast; `901` → "demo environment" guidance toast linking to docs.
  - Binary responses (`blob`/`arraybuffer`) pass through unless they are `application/json` (download failures).
- `index.ts` — thin wrapper exposing `get / post / delete / put / download / upload / postOriginal`. Use these instead of touching `service` directly.

### API surface (`src/api`)

Mirrors backend modules one directory per active business module: `ai/`, `im/`, `infra/`, `login/`, `mp/`, `system/`. Each file typically pairs a typed request function with a `<Resp>Response` type from `./types.ts`.

The `ai/` API surface is the largest and includes sub-domains: `chat/`, `image/`, `knowledge/`, `mindmap/`, `model/`, `music/`, `workflow/`, `write/`.

### Layout (`src/layout`)

- `Layout.vue` is a TSX component that switches on `appStore.getLayout` and renders one of four modes (`classic`, `topLeft`, `top`, `cutMenu`) via `components/useRenderLayout.tsx`.
- `Layout` is exported from `src/utils/routerHelper.ts` and used as the `component` field for any route that should be wrapped in chrome.
- Top-level chrome pieces live under `src/layout/components/`: `Menu/`, `TagsView/`, `TabMenu/`, `UserInfo/`, `Setting/` (drawer for theme/layout config), `Breadcrumb/`, `ContextMenu/`, `Footer/`, `Logo/`, `LocaleDropdown/`, `SizeDropdown/`, `ThemeSwitch/`, `TenantVisit/`, `Screenfull/`.

### Hooks (`src/hooks/web`)

Reusable composables that views import directly. Frequently used:

- `useTable` — El-Table + El-Pagination + search form glue; emits `register` to bind a ref.
- `useCrudSchemas` — schema-driven CRUD column definitions consumed by `useTable`.
- `useForm` — El-Form wrapper.
- `useMessage` / `useI18n` / `useTitle` / `useNProgress` / `usePageLoading` / `useDict` / `useEmitt`.
- `useCache` (`wsCache` wrapper over `web-storage-cache`) — keys centralized in `CACHE_KEY`.

These are also auto-imported into every file via `unplugin-auto-import` (see `build/vite/index.ts`).

### Global components (`src/components`)

Heavyweight cross-feature widgets (auto-registered via `unplugin-vue-components`): `Form`, `Table`, `Echart`, `Editor` (wangEditor), `Cropper`, `Crontab`, `Descriptions`, `DictTag`, `DocAlert`, `Highlight`, `IFrame`, `Icon`, `ImageViewer`, `Infotip`, `InputPassword`, `JsonEditor`, `MarkdownView`, `Pagination`, `Qrcode`, `Search`, `ShortcutDateRangePicker`, `SummaryCard`, `Tinyflow`, `UploadFile`, `UserSelectForm`, etc.

Removed (along with their owning modules): `bpmnProcessDesigner`, `SimpleProcessDesignerV2`, `DiyEditor`, `MagicCubeEditor`, `AppLinkInput`.

### Build / tooling

- **Vite** config (`vite.config.ts`) injects `@use "src/styles/variables.scss" as *;` into every SCSS file *except* `variables.scss` and `global.module.scss` (Windows-specific workaround for duplicate-variable errors).
- Code splitting: `echarts`, `form-create`, `form-designer` get their own chunks (`build/vite/index.ts` → `build/vite/optimize.ts`).
- Vite plugins (see `build/vite/index.ts`): `unplugin-auto-import` (Vue/vue-router + the project's hooks/utils), `unplugin-vue-components` + `ElementPlusResolver`, `unplugin-element-plus`, `vite-plugin-eslint2`, `vite-plugin-svg-icons-ng`, `unocss/vite`, `@intlify/unplugin-vue-i18n` (compositionOnly, runtimeOnly), `vite-plugin-progress`, `vite-plugin-ejs`, `vite-plugin-top-level-await`, `vite-plugin-compression` (gzip).
- **UnoCSS** (`uno.config.ts`) uses `presetUno({ dark: 'class', attributify: false })` plus a few custom rules (`custom-hover`, `layout-border__left/right/top/bottom`) and a `wh-full` shortcut.
- **ESLint** (`eslint.config.mjs`, flat config) layers `tseslint.configs.recommended` + `pluginVue['flat/recommended']` + `unocss` flat preset. Vue files use `vue-eslint-parser` with TS as the inner parser. Auto-import globals come from `./.eslintrc-auto-import.json`.
- **Prettier**: 2 spaces, single quotes, no semicolons, 100-col width, `vueIndentScriptAndStyle: false`.
- **Stylelint** (`stylelint.config.js`): `stylelint-config-standard` + property-order; ignores JS/TS files.

### Token / cache keys

`web-storage-cache` is the single source of truth for non-HTTP persistent client state:

- `ACCESS_TOKEN`, `REFRESH_TOKEN` (`src/utils/auth.ts`).
- `CACHE_KEY` namespace in `src/hooks/web/useCache.ts`: `USER`, `ROLE_ROUTERS`, `LoginForm`, `TenantId`, `VisitTenantId`.
- Login form password is encrypted with `jsencrypt` before storage (see `getLoginForm` / `setLoginForm`).

### Multi-tenant

When `VITE_APP_TENANT_ENABLE === 'true'`, every non-whitelisted request carries `tenant-id`; requests that also carry `Authorization` additionally carry `visit-tenant-id`. Tenant switching UI lives at `src/layout/components/TenantVisit/`.

### `src/utils/dict.ts` (DICT_TYPE enum)

After cleanup, only dict keys for the active modules remain:

- **COMMON**: `USER_TYPE`, `COMMON_STATUS`, `TERMINAL`, `DATE_INTERVAL`
- **SYSTEM**: `SYSTEM_USER_SEX`, `SYSTEM_MENU_TYPE`, `SYSTEM_ROLE_TYPE`, `SYSTEM_DATA_SCOPE`, `SYSTEM_NOTICE_TYPE`, `SYSTEM_LOGIN_TYPE`, `SYSTEM_LOGIN_RESULT`, `SYSTEM_SMS_*`, `SYSTEM_OAUTH2_GRANT_TYPE`, `SYSTEM_MAIL_SEND_STATUS`, `SYSTEM_NOTIFY_TEMPLATE_TYPE`, `SYSTEM_SOCIAL_TYPE`
- **INFRA**: `INFRA_BOOLEAN_STRING`, `INFRA_JOB_STATUS`, `INFRA_JOB_LOG_STATUS`, `INFRA_API_ERROR_LOG_PROCESS_STATUS`, `INFRA_CONFIG_TYPE`, `INFRA_CODEGEN_*`, `INFRA_FILE_STORAGE`, `INFRA_OPERATE_TYPE`
- **MP**: `MP_AUTO_REPLY_REQUEST_MATCH`, `MP_MESSAGE_TYPE`
- **AI**: `AI_PLATFORM`, `AI_MODEL_TYPE`, `AI_IMAGE_STATUS`, `AI_MUSIC_STATUS`, `AI_GENERATE_MODE`, `AI_WRITE_*`, `AI_MCP_CLIENT_NAME`
- **IM**: `IM_MESSAGE_TYPE`, `IM_PRIVATE_MESSAGE_STATUS`, `IM_GROUP_*`, `IM_FRIEND_*`, `IM_GROUP_*`, `IM_RTC_*`, `IM_CHANNEL_MATERIAL_TYPE`

### `src/utils/constants.ts`

Only COMMON / SYSTEM / INFRA enums remain. Notable: `CommonStatusEnum`, `UserTypeEnum.ADMIN` (the old `MEMBER` member was removed), `SystemMenuTypeEnum`, `SystemRoleTypeEnum`, `SystemDataScopeEnum`, `SystemUserSocialTypeEnum`, `SystemUserSexEnum`, `InfraCodegenTemplateTypeEnum`, `InfraJobStatusEnum`, `InfraApiErrorLogProcessStatusEnum`, `AreaLevelEnum`.

## Conventions & Gotchas

- **Alias**: `@/` → `src/`. Always use it (configured in `vite.config.ts` and `tsconfig.json`).
- **Auto-imports**: `ref`, `computed`, `watch`, `useRoute`, `useI18n`, `useTable`, `useCrudSchemas`, `required`, `DICT_TYPE`, etc. are available without imports — see `build/vite/index.ts` for the full list. Their typings live in `src/types/auto-imports.d.ts`.
- **`auto-imports.d.ts` is generated, not committed**: Vite's `unplugin-auto-import` produces `src/types/auto-imports.d.ts` and `src/types/auto-components.d.ts` on first `pnpm dev` / `pnpm build`. They are NOT in git (typically gitignored or only present after first build). Run `pnpm dev` once after a fresh `pnpm i` before `pnpm ts:check` or vue-tsc will report false-positive errors about missing `ref` / `computed` / `useMessage` etc.
- **Element Plus**: do NOT manually `import { ElButton } from 'element-plus'` in components — the auto-import resolver handles it. For programmatic use (e.g. `ElMessage`), import normally.
- **Dynamic route components**: backend `component` strings must match a path under `src/views/`. They are resolved via `import.meta.glob('../views/**/*.{vue,tsx}')` at build time — adding a new view directory under `src/views/` is automatically picked up.
- **Dynamic-import failure recovery**: if a chunk hash mismatches, both `router.onError` (`src/router/index.ts`) and the `vite:preloadError` listener in `main.ts` reload the page or navigate back. Hot-swap only — don't try to recover programmatically.
- **Naming**: vue-router 5 requires unique route names. `routerHelper.ts` has logic to rename same-named parent/child pairs (e.g. add `Parent` suffix and fold a single default child into the parent).
- **Non-Latin comments**: code and comments are Chinese-first (`芋道` style). Match that style when editing.
- **No `package-lock.json`** — pnpm only.
- **No `dist/` in source**; build output goes to `dist/` (or `VITE_OUT_DIR`).
- **i18n**: keys live in `src/locales/zh-CN.ts` and `en.ts`; routes register with `t('router.xxx')` in `remaining.ts`.
- **Permission directives**: `setupAuth` wires `v-auth="['system:user:create']"` for button-level control (see `src/directives/permission/`).
- **Strict TS but permissive lint**: `tsconfig.json` has `strict: true` and `noUnusedLocals/Parameters: true`, but ESLint disables many `@typescript-eslint/*` rules and most Vue style rules — see `eslint.config.mjs`.
- **Known pre-existing TS errors**: vue-tsc will report ~150 pre-existing errors (mostly `noUnusedLocals` and `PropertyKey` type-narrowing) in files unrelated to module deletions. These are Yudao-upstream issues, not regressions from the module cleanup.

## Where to Look

| Task                                          | Start here                                                                            |
| --------------------------------------------- | ------------------------------------------------------------------------------------- |
| Add a new AI feature page                     | `src/views/ai/<sub>/...` + matching `src/api/ai/<sub>/...`; routes usually added via backend menu |
| Add a new admin/system page                   | `src/views/system/<sub>/...` + matching `src/api/system/<sub>/...`; ensure component path matches backend `component` string |
| Add a new sidebar/layout mode                 | `src/store/modules/app.ts` (layout list) + `src/layout/components/useRenderLayout.tsx` |
| Change auth flow                              | `src/permission.ts`, `src/store/modules/user.ts`, `src/utils/auth.ts`, `src/config/axios/service.ts` |
| Change request base URL or proxy              | `.env*` files + `src/config/axios/config.ts` (`VITE_BASE_URL`/`VITE_API_URL`)        |
| Add a global hook/composable                  | `src/hooks/web/use<Name>.ts` + register in `build/vite/index.ts` `AutoImport.imports`  |
| Add a global component                        | `src/components/<Name>/` — auto-registered if glob matches `src/components/**/*.{vue,md}` |
| Adjust SCSS variables                         | `src/styles/variables.scss` (auto-injected into every `.scss`/`.vue` style block)    |
| Tweak tab/menu/breadcrumb behavior            | `src/store/modules/{tagsView,permission,app}.ts` + `src/layout/components/*`         |
| Add a new dict key                            | `src/utils/dict.ts` (`DICT_TYPE` enum), then reference via auto-imported `DICT_TYPE.<NAME>` |

## Backend Pairing

This UI is half of a pair. It expects a Yudao Java backend (`yudao-server`) reachable at `VITE_BASE_URL`. Without it, login and most API calls fail; the dev `901` toast is a hint you're talking to a demo deployment. See https://doc.iocoder.cn/quick-start/ for the bootstrap doc.

For this fork's AI middle-platform focus, the backend needs the AI module endpoints (chat / image / knowledge / workflow / model) under `/admin-api/ai/...`. System/Infra/MP/IM endpoints under their standard paths are also required for the admin shell to function.