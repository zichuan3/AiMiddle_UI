# Project Structure

> Snapshot of `yudao-ui-admin-vue3` after removing 9 business modules (bpm/pay/mall/member/crm/erp/wms/mes/iot) to focus on the AI middle-platform ("AiMiddelPlateForm") fork.
>
> Last updated: 2026-06-18

## Top-Level Layout

```
yudao-ui-admin-vue3/
├── .editorconfig          # 2-space LF; UTF-8; 100-col line width
├── .env / .env.dev /      # Per-mode environment variables (5 files)
│   .env.local /
│   .env.prod /
│   .env.stage /
│   .env.test
├── .eslintrc-auto-import.json
├── .image/                # README screenshots (gitignored)
├── .prettierignore
├── .stylelintignore
├── .vscode/
├── CLAUDE.md              # AI assistant guidance (project rules)
├── LICENSE
├── README.md              # 芋道 upstream documentation (Chinese)
├── build/                 # Build-time tooling
│   └── vite/
│       ├── index.ts       # Vite plugin composition
│       └── optimize.ts    # Dep pre-bundling include/exclude
├── eslint.config.mjs      # Flat ESLint config
├── index.html
├── package.json           # pnpm scripts + dependencies
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── postcss.config.js
├── prettier.config.js     # 2-space, single quotes, no semis
├── public/
│   ├── favicon.ico
│   └── logo.gif
├── src/                   # All application source (see below)
├── stylelint.config.js
├── tsconfig.json          # strict mode; `@/*` → `src/*`
├── types/                 # Global ambient .d.ts
│   ├── components.d.ts
│   ├── dom7.d.ts
│   ├── env.d.ts
│   ├── global.d.ts        # AppRouteRecordRaw, PageResult<T>, Recordable, etc.
│   ├── router.d.ts
│   ├── svg-icons-register.d.ts
│   └── wangeditor-types.d.ts
├── uno.config.ts          # UnoCSS config (preset-uno, custom rules)
├── vite.config.ts         # Vite config (SCSS injection, code splitting)
└── web-types.json         # IDE component catalog
```

## `src/` Tree (Top 3 Levels)

```
src/
├── App.vue
├── main.ts                # Boot order: UnoCSS → SVG → i18n → Pinia → components → ElementPlus → FormCreate → router → directives → mount
├── permission.ts          # Global router guard (auth + dict + dynamic route injection)
│
├── api/                   # Backend HTTP clients (one dir per active business module)
│   ├── ai/                # ← main feature
│   ├── im/                # ← instant messaging
│   ├── infra/             # ← system infrastructure (codegen, jobs, files, config, etc.)
│   ├── login/             # ← auth flow
│   ├── mp/                # ← WeChat official-account
│   └── system/            # ← RBAC, users, roles, depts, dicts, sms, oauth2, etc.
│
├── assets/                # Static resources
│   ├── ai/  audio/  imgs/  map/  svgs/   # SVGs auto-registered as `icon-[dir]-[name]`
│
├── components/            # Global cross-feature widgets (auto-registered via unplugin-vue-components)
│   ├── Backtop/  Card/  ColorInput/  ConfigGlobal/  ContentDetailWrap/  ContentWrap/
│   ├── CountTo/  Crontab/  Cropper/  DeptSelectForm/  Descriptions/  Dialog/
│   ├── DictTag/  DocAlert/  Draggable/  Echart/  Editor/  Error/  Form/
│   ├── FormCreate/  Highlight/  IFrame/  Icon/  ImageViewer/  Infotip/
│   ├── InputPassword/  InputWithColor/  JsonEditor/  Map/  MarkdownView/
│   ├── OperateLogV2/  Pagination/  Qrcode/  RouterSearch/  Search/
│   ├── ShortcutDateRangePicker/  Sticky/  SummaryCard/  Table/  Tinyflow/
│   ├── Tooltip/  UploadFile/  UserSelectForm/  Verifition/  VerticalButtonGroup/
│   ├── XButton/
│   └── index.ts           # setupGlobCom entry
│
├── config/
│   └── axios/
│       ├── config.ts      # base_url, success code 200, 30s timeout
│       ├── errorCode.ts   # Error code → message mapping
│       ├── index.ts       # request() wrapper exposing get/post/put/delete/upload/download
│       └── service.ts     # Axios instance + request/response interceptors (token, tenant, encryption, refresh)
│
├── directives/
│   ├── index.ts
│   └── permission/        # v-auth directive (button-level RBAC)
│
├── hooks/                 # Composables
│   ├── event/
│   │   └── useScrollTo.ts
│   └── web/               # Reusable auto-imported hooks
│       ├── useCache.ts    # web-storage-cache wrapper (wsCache, CACHE_KEY)
│       ├── useCrudSchemas.ts
│       ├── useDesign.ts
│       ├── useEmitt.ts
│       ├── useForm.ts
│       ├── useI18n.ts
│       ├── useIcon.ts
│       ├── useLocale.ts
│       ├── useMessage.ts
│       ├── useNProgress.ts
│       ├── useNetwork.ts
│       ├── useNow.ts
│       ├── usePageLoading.ts
│       ├── useTable.ts
│       ├── useTagsView.ts
│       ├── useTimeAgo.ts
│       ├── useTitle.ts
│       ├── useValidator.ts
│       └── useWatermark.ts
│
├── layout/
│   ├── Layout.vue         # TSX; switches between classic/topLeft/top/cutMenu
│   └── components/
│       ├── AppView.vue  Breadcrumb/  Collapse/  ContextMenu/  Footer/
│       ├── LocaleDropdown/  Logo/  Menu/  Message/  Screenfull/
│       ├── Setting/         # Theme/layout drawer
│       ├── SizeDropdown/  TabMenu/  TagsView/  TenantVisit/  ThemeSwitch/
│       ├── ToolHeader.vue
│       ├── UserInfo/
│       └── useRenderLayout.tsx
│
├── locales/
│   ├── en.ts
│   └── zh-CN.ts
│
├── plugins/               # Vite-time plugin setups registered in main.ts
│   ├── animate.css/
│   ├── echarts/             # Tree-shaken ECharts registration
│   ├── elementPlus/
│   ├── formCreate/
│   ├── svgIcon/             # vite-plugin-svg-icons-ng registration
│   ├── tongji/              # 百度统计
│   ├── unocss/
│   └── vueI18n/
│
├── router/
│   ├── index.ts            # createWebHistory + scroll behavior + dynamic-import recovery
│   └── modules/
│       └── remaining.ts    # Static routes (login, errors, profile, /ai/*, /im/*, catch-all)
│
├── store/                  # Pinia
│   ├── index.ts            # createPinia + pinia-plugin-persistedstate
│   └── modules/
│       ├── app.ts          # layout mode, collapse, mobile
│       ├── dict.ts         # global DICT_TYPE → label lookup
│       ├── locale.ts
│       ├── lock.ts         # screen lock
│       ├── permission.ts   # backend menu → router tree
│       ├── tagsView.ts     # tab list
│       └── user.ts         # user info, roles, permissions
│
├── styles/
│   ├── FormCreate/
│   ├── global.module.scss  # SCSS variables namespace
│   ├── index.scss          # global stylesheet
│   ├── theme.scss
│   ├── var.css             # CSS custom properties
│   └── variables.scss      # Auto-injected into every .scss/.vue file (vite.config.ts)
│
├── types/                  # Ambient TS declarations (typed auto-imports go in auto-imports.d.ts after first dev)
│   ├── components.d.ts
│   ├── configGlobal.d.ts
│   ├── contextMenu.d.ts
│   ├── descriptions.d.ts
│   ├── elementPlus.d.ts
│   ├── form.d.ts
│   ├── icon.d.ts
│   ├── infoTip.d.ts
│   ├── layout.d.ts
│   ├── localeDropdown.d.ts
│   ├── qrcode.d.ts
│   ├── table.d.ts
│   └── theme.d.ts
│
├── utils/                  # 27 pure-utility files
│   ├── Logger.ts  auth.ts  color.ts  constants.ts  cron.ts  dateUtil.ts
│   ├── dict.ts              # DICT_TYPE enum (auto-imported)
│   ├── domUtils.ts  download.ts  encrypt.ts (ApiEncrypt)  file.ts
│   ├── filt.ts  formCreate.ts  formRules.ts (required auto-imported)
│   ├── formatTime.ts  formatter.ts  index.ts  is.ts  jsencrypt.ts
│   ├── layout.ts  permission.ts  propTypes.ts  routeParams.ts
│   ├── routerHelper.ts      # generateRoute() + Layout/getParentLayout/IFrameView
│   ├── tree.ts  tsxHelper.ts  url.ts
│
└── views/                  # Page components (lazy-loaded by router)
    ├── Error/      # 403, 404, 500
    ├── Home/       # Workplace dashboard
    ├── IFrame/
    ├── Login/      # Login, SocialLogin, Register, etc.
    ├── Profile/
    ├── Redirect/
    ├── ai/         # ← Main feature: chat/image/knowledge/mindmap/model/music/workflow/write
    ├── im/         # Instant messaging
    ├── infra/      # Codegen, jobs, files, config, redis monitor, etc.
    ├── mp/         # WeChat official-account
    ├── report/     # Dashboard designer (JimuBI)
    └── system/     # RBAC, users, roles, depts, dicts, sms, oauth2, mail, etc.
```

## API Surface (`src/api`)

| Directory   | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `ai/`       | AI middle-platform APIs (chat, image, knowledge, mindmap, model, music, workflow, write) |
| `im/`       | Instant messaging (friend, group, message, channel, RTC)                |
| `infra/`    | Code generation, jobs, files, configuration, data-source                 |
| `login/`    | Authentication (`login`, `getInfo`, `logout`, `refresh-token`, captcha) |
| `mp/`       | WeChat official-account (account, menu, message, material, tag, draft, user, statistics, auto-reply, free-publish) |
| `system/`   | User/role/menu/dept/dict/post/notice/sms/mail/oauth2/social/tenant/tenantPackage/area/loginLog/operateLog |

## Components Inventory (`src/components`)

47 global widget directories. Auto-registered via `unplugin-vue-components` (ElementPlusResolver + custom globs):

- **Forms & Tables**: `Form`, `FormCreate`, `Table`, `Descriptions`, `Pagination`
- **Editors**: `Editor` (wangEditor 5), `Cropper`, `JsonEditor`, `Crontab`, `MarkdownView`, `Tinyflow` (AI workflow)
- **Pickers & Selects**: `DeptSelectForm`, `UserSelectForm`, `ColorInput`, `ShortcutDateRangePicker`, `InputPassword`, `InputWithColor`
- **Display**: `Card`, `ContentWrap`, `ContentDetailWrap`, `DictTag`, `Highlight`, `Icon`, `ImageViewer`, `Infotip`, `Qrcode`, `SummaryCard`, `Tooltip`, `DocAlert`
- **Charts & Maps**: `Echart` (ECharts 6 wrapper), `Map`
- **File**: `UploadFile`, `Verifition` (slider-captcha)
- **UI primitives**: `Backtop`, `ConfigGlobal`, `CountTo`, `Dialog`, `Draggable`, `Error`, `IFrame`, `MarkdownView`, `OperateLogV2`, `RouterSearch`, `Search`, `Sticky`, `VerticalButtonGroup`, `XButton`

## Views Inventory (`src/views`)

```
src/views/
├── ai/                    ← Main feature for this fork
│   ├── chat/             (index/, manager/)
│   ├── image/            (index/, manager/, square/)
│   ├── knowledge/        (doc/form/, knowledge/, knowledge/retrieval/, segment/)
│   ├── mindmap/          (index/, manager/)
│   ├── model/            (apiKey/, chatRole/, model/, tool/ — each with Form.vue)
│   ├── music/            (index/{list,mode,title}/, manager/)
│   ├── utils/            (constants.ts, utils.ts — AI enums/helpers)
│   └── workflow/         (form/{BasicInfo.vue, WorkflowDesign.vue})
│   ├── write/            (index/, manager/)
│
├── system/                (largest after ai)
│   ├── area/  dept/  dict/{data/}  loginlog/
│   ├── mail/{account,log,template/components}/  menu/  notice/
│   ├── notify/{msg,my,template/components}/  oauth2/{client,token}/  operatelog/
│   ├── post/  role/{components}/  sms/{channel,log,template/components}/
│   ├── social/{client,user}/  tenant/  tenantPackage/
│   └── user/{components}/
│
├── infra/                 codegen, job, file, config, redis, data-source, etc.
├── im/                    chat home, friend, group, message
├── mp/                    WeChat: account, menu, message, material, tag, draft, etc.
├── report/                JimuBI dashboard designer
│
├── Home/                  Workplace dashboard
├── Login/                 Login, SocialLogin, Register, etc.
├── Profile/               User profile
├── Error/                 403, 404, 500
├── Redirect/              Route redirect helper
└── IFrame/                IFrame container page
```

## Store Modules (`src/store/modules`)

| File             | Purpose                                                                                  |
|------------------|------------------------------------------------------------------------------------------|
| `app.ts`         | Layout mode (`classic` / `topLeft` / `top` / `cutMenu`), sidebar collapse, mobile flag    |
| `dict.ts`        | Global dictionary cache, loaded once per session via `setDictMap()`                      |
| `locale.ts`      | UI language                                                                              |
| `lock.ts`        | Screen lock                                                                              |
| `permission.ts`  | Backend menu → router tree + tab-menu routers                                            |
| `tagsView.ts`    | Visited tab list                                                                         |
| `user.ts`        | Current user info, roles, permissions (Set), `isSetUser` flag; caches `wsCache.get(USER)` |

Always use the `useXxxStoreWithOut()` export when calling outside `setup()` (e.g. inside `permission.ts`).

## Hooks (`src/hooks/web`)

Auto-imported via `unplugin-auto-import`. See `build/vite/index.ts` for the full list. Most-used:

- `useTable` — El-Table + El-Pagination + search form glue
- `useCrudSchemas` — schema-driven CRUD column definitions
- `useForm` — El-Form wrapper
- `useMessage` / `useI18n` / `useTitle` / `useNProgress` / `usePageLoading` / `useDict` / `useEmitt`
- `useCache` (`wsCache` wrapper over `web-storage-cache`) — keys centralized in `CACHE_KEY`

## Utils (`src/utils`)

27 utility files. Highlights:

- `auth.ts` — `getAccessToken` / `getRefreshToken` / `setToken` / `removeToken` / `formatToken` / `getTenantId` / `setVisitTenantId`; uses `web-storage-cache`
- `dict.ts` — `DICT_TYPE` enum (auto-imported) + helpers (`getDictOptions`, `getIntDictOptions`, `getStrDictOptions`, `getBoolDictOptions`, `getDictObj`, `getDictLabel`)
- `constants.ts` — module-specific enums (only COMMON/SYSTEM/INFRA remain after cleanup)
- `routerHelper.ts` — `Layout` / `getParentLayout` / `IFrameView` components + `generateRoute()` + `flatMultiLevelRoutes()` + name-folding logic for vue-router 5's unique-name requirement
- `routeParams.ts` — parse route path / query / hash, used by `generateRoute()`
- `formRules.ts` — `required` validator (auto-imported)
- `encrypt.ts` — `ApiEncrypt` (request/response encryption)
- `jsencrypt.ts` — RSA encryption used by login-form persistence
- `dateUtil.ts` — dayjs wrapper
- `permission.ts` — `hasPermission` helper used by `v-auth`

## Plugins (`src/plugins`)

| Plugin         | Purpose                                                              |
|----------------|----------------------------------------------------------------------|
| `unocss`       | Atomic CSS — auto-imported first                                      |
| `svgIcon`      | `vite-plugin-svg-icons-ng` registration; icon IDs = `icon-[dir]-[name]` |
| `vueI18n`      | Composition-only i18n; must be awaited before router                  |
| `elementPlus`  | Element Plus setup (i18n locale, etc.)                                |
| `formCreate`   | FormCreate designer & element-ui adapter                             |
| `echarts`      | Tree-shaken ECharts core + components (avoid pulling all charts)     |
| `animate.css`  | CSS animation library                                                 |
| `tongji`       | Baidu Tongji analytics                                               |

## Static Routes (`src/router/modules/remaining.ts`, 380 lines)

| Block                          | Purpose                                          |
|--------------------------------|--------------------------------------------------|
| `/redirect`                    | Route redirect helper                            |
| `/` (Home → /index)            | Workplace dashboard                              |
| `/user/profile`                | User profile                                     |
| `/user/notify-message`         | My in-site messages                              |
| `/dict/type/data/:dictType`    | Dict data list                                   |
| `/codegen/edit`                | Code-gen table edit                              |
| `/job/job-log`                 | Job log                                          |
| `/login` / `/sso`              | Login pages (different components, same view)    |
| `/social-login`                | OAuth callback                                   |
| `/403`, `/404`, `/500`         | Error pages                                      |
| `/:pathMatch(.*)*`             | Catch-all 404                                    |
| `/ai/*` (8 children)           | AI image square, knowledge documents, retrieval, segments, workflow create/update |
| `/im/home/{conversation,contact}` | IM chat shell                                  |

## Build Pipeline (`build/vite/`)

`build/vite/index.ts` composes these Vite plugins:

- `@vitejs/plugin-vue`, `@vitejs/plugin-vue-jsx`
- `unocss/vite`
- `vite-plugin-progress` (CLI progress)
- `unplugin-element-plus/vite`
- `unplugin-auto-import/vite` — auto-imports Vue, vue-router, plus project hooks (`useI18n`, `useMessage`, `useTable`, `useCrudSchemas`, `required`, `DICT_TYPE`)
- `unplugin-vue-components/vite` — auto-registers components from `src/components/**/*.{vue,md}` plus ElementPlusResolver
- `vite-plugin-eslint2` (lint on save)
- `@intlify/unplugin-vue-i18n/vite` (compositionOnly, runtimeOnly)
- `vite-plugin-svg-icons-ng` (`src/assets/svgs` → `icon-[dir]-[name]`)
- `vite-plugin-compression` (gzip, threshold 10KB)
- `vite-plugin-ejs`
- `vite-plugin-top-level-await`

`build/vite/optimize.ts` controls pre-bundling: includes `qs`, `axios`, `pinia`, `echarts/*`, `wangeditor-next/*`, `element-plus` (and many specific Element Plus CSS paths), `@element-plus/icons-vue`, `markdown-it`, `markmap-*`, `highlight.js`, etc.

## Scripts (`package.json`)

```bash
pnpm i                      # install
pnpm dev                    # vite --mode env.local
pnpm dev-server             # vite --mode dev
pnpm ts:check               # vue-tsc --noEmit
pnpm build:local/dev/test/stage/prod
pnpm serve:dev/prod
pnpm preview                # build:local + vite preview
pnpm clean                  # rimraf node_modules
pnpm clean:cache            # rimraf node_modules/.cache
pnpm lint:eslint            # eslint --fix ./src
pnpm lint:format            # prettier
pnpm lint:style             # stylelint
pnpm lint:lint-staged       # pre-commit hook
```

## Environment Variables

| Variable                  | Used in                            | Notes                                           |
|---------------------------|------------------------------------|-------------------------------------------------|
| `VITE_BASE_PATH`          | `vite.config.ts` `base`, router history | URL prefix                                     |
| `VITE_PORT`               | `vite.config.ts`                   | Dev server port                                 |
| `VITE_OPEN`               | `vite.config.ts`                   | Open browser on dev start                       |
| `VITE_BASE_URL`           | `src/config/axios/config.ts`       | Backend root URL                                |
| `VITE_API_URL`            | `src/config/axios/config.ts`       | API path prefix (e.g. `/admin-api`)             |
| `VITE_OUT_DIR`            | `vite.config.ts`                   | Build output dir                                |
| `VITE_SOURCEMAP`          | `vite.config.ts`                   | `true` → inline sourcemap                       |
| `VITE_DROP_DEBUGGER/CONSOLE` | `vite.config.ts`                 | Strip in production build                       |
| `VITE_APP_TENANT_ENABLE`  | `src/config/axios/service.ts`      | `true` → send `tenant-id` headers               |
| `VITE_APP_TITLE`          | `main.ts` welcome message          | Display name                                    |

`VITE_MALL_H5_DOMAIN` was removed along with the mall module.

## Style System

- **UnoCSS** (atomic CSS, class-based dark mode): rules in `uno.config.ts`. Custom rules: `custom-hover`, `layout-border__left|right|top|bottom`. Shortcut: `wh-full`.
- **SCSS** (`src/styles/variables.scss`): injected into every `.scss`/`.vue` style block via `additionalData` in `vite.config.ts`. Files `variables.scss` and `global.module.scss` are excluded to avoid duplicate-variable errors (Windows-specific).
- **CSS variables** (`src/styles/var.css`): runtime theme tokens.
- **Stylelint**: `stylelint-config-standard` + `stylelint-order` enforcing property order.

## Type System

- `tsconfig.json` — `strict: true`, `noUnusedLocals/Parameters: true`, `paths: { "@/*": ["src/*"] }`, includes `types/**/*.d.ts` and `src/types/auto-{imports,components}.d.ts` (the latter two are Vite-generated, not committed).
- `types/global.d.ts` — `Nullable`, `Recordable`, `PageResult<T>`, `IResponse<T>`, `AxiosConfig`, `AxiosMethod`, etc.
- `types/env.d.ts` — Vite env types.
- `types/wangeditor-types.d.ts` — WangEditor custom typings.

## Removed (No Longer Referenced)

| Removed                                             | Why                                                            |
|-----------------------------------------------------|----------------------------------------------------------------|
| `src/views/{bpm,pay,mall,member,crm,erp,wms,mes,iot}/` | Business modules out of scope for AI middle-platform        |
| `src/api/{bpm,pay,mall,member,crm,erp,wms,mes,iot}/`   | Same                                                        |
| `src/components/{bpmnProcessDesigner,SimpleProcessDesignerV2,DiyEditor,MagicCubeEditor,AppLinkInput}/` | Only used by removed modules                |
| `src/store/modules/{bpm,mall}/`                      | Module-specific Pinia stores                                  |
| `src/utils/dict.ts`: `BPM_*`, `PAY_*`, `MEMBER_*`, `CRM_*`, `ERP_*`, `WMS_*`, `MES_*`, `IOT_*`, `MALL_*` (商品/交易/营销) | Module-specific dict keys |
| `src/utils/constants.ts`: `PayChannelEnum`, `PayDisplayModeEnum`, `PayType`, `PayOrderStatusEnum`, `ProductSpuStatusEnum`, `CouponTemplateValidityTypeEnum`, `CouponTemplateTakeTypeEnum`, `PromotionProductScopeEnum`, `PromotionConditionTypeEnum`, `PromotionDiscountTypeEnum`, `BrokerageBindModeEnum`, `BrokerageEnabledConditionEnum`, `BrokerageRecordBizTypeEnum`, `BrokerageWithdrawStatusEnum`, `BrokerageWithdrawTypeEnum`, `DeliveryTypeEnum`, `TradeOrderStatusEnum`, `ErpBizType`, `BpmModelType`, `BpmModelFormType`, `BpmProcessInstanceStatus`, `BpmAutoApproveType`, `UserTypeEnum.MEMBER` | Module-specific enums |
| `src/main.ts`: `setupWangEditorPlugin` (BPM print template), `vue3-print-nb` print plugin | BPM-specific |
| `package.json` deps: `bpmn-js`, `bpmn-js-properties-panel`, `bpmn-js-token-simulation`, `camunda-bpmn-moddle`, `diagram-js`, `min-dash`, `snabbdom`, `vue3-print-nb`, `dhtmlx-gantt` | Only used by removed modules |
| `.env.*`: `VITE_MALL_H5_DOMAIN`                      | Mall-specific                                                 |

> If you need to re-introduce any of these, restore the matching `src/views/<module>/`, `src/api/<module>/`, dict constants, and run `pnpm i` to re-pull the dependencies. See `git log` for the cleanup commit details.