# Aroma Theme — Shopify Theme

A custom Shopify theme based on **Horizon 4.1.5**, built for **Aroma Magic** (beauty/wellness store).

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** ≥ 18
- **Shopify CLI** ≥ 3.0 (`npm install -g @shopify/cli`)
- A Shopify store (configured in `package.json` scripts)

### Installation

```bash
# Install dependencies
npm install

# Verify Shopify CLI auth
shopify auth whoami
```

---

## 📦 Available Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start local development server with live reload |
| `npm run dev:tunnel` | Start dev server with public tunnel URL |
| `npm run push` | Push theme to live store |
| `npm run push:unpublished` | Push as unpublished theme |
| `npm run pull` | Pull latest theme from store |
| `npm run check` | Run Theme Check (liquid linting) |
| `npm run check:ci` | Run Theme Check with strict error level |
| `npm run lint:js` | Lint JavaScript files |
| `npm run lint:js:fix` | Lint and auto-fix JavaScript |
| `npm run format` | Format all files with Prettier |
| `npm run format:check` | Check formatting without changes |
| `npm run validate` | Run all checks (Theme Check + JS lint) |
| `npm run theme:info` | Show current theme info |
| `npm run theme:list` | List all themes in store |

---

## 🏗 Project Structure

```
├── assets/              # JavaScript (ES modules), CSS via Liquid, SVG icons
│   ├── *.js            # 60+ component modules
│   ├── global.d.ts     # TypeScript declarations
│   └── jsconfig.json   # JS/TS path aliases (@theme/*)
├── config/
│   ├── settings_schema.json   # Theme settings definition (2120 lines)
│   └── settings_data.json     # Current theme configuration
├── layout/
│   ├── theme.liquid    # Main layout
│   └── password.liquid # Password page layout
├── locales/            # 30+ translation files (JSON)
├── sections/           # 30+ section files (Online Store 2.0)
│   ├── header.liquid   # Custom header with mega menu
│   ├── product-information.liquid
│   ├── aroma-video-scroller.liquid  # Custom video scroller
│   └── aroma-divider.liquid         # Custom divider
├── snippets/           # 100+ reusable snippets
├── templates/          # JSON templates (OS 2.0)
├── blocks/             # 80+ block definitions
├── .claude/            # Claude Code settings
│   └── settings.json   # Git guardrails
└── package.json        # This file
```

---

## 🎨 Theme Features

- **Custom Header**: Transparent/sticky modes, mega menu, mobile drawer
- **Color Palette**: 4-color system with smart contrast
- **Typography**: 4 font families (body, subheading, heading, accent) with fluid H1–H6 sizing
- **Animations**: Page transitions, card hover effects (lift/scale/zoom)
- **Cart**: Drawer or page mode
- **Product**: Media gallery, variant pickers (buttons/swatches), sticky add-to-cart
- **Custom Sections**: Video scroller, dividers, 3D hero

---

## 🔧 Development Workflow

### 1. Start Development

```bash
npm run dev
# Opens http://127.0.0.1:9292 with live reload
```

### 2. Make Changes

- Edit sections, snippets, assets
- Changes auto-reload in browser
- Theme Check runs on save (if editor configured)

### 3. Validate Before Commit

```bash
npm run validate
# Runs Theme Check + ESLint
```

### 4. Commit & Push

```bash
git add .
git commit -m "feat: your change description"
# Git guardrails will prompt for confirmation on push
```

---

## 📝 Code Style

- **Liquid**: Theme Check (Shopify's linter)
- **JavaScript**: ESLint + Prettier (@shopify/esnext config)
- **JSON**: Prettier (2-space indent)
- **Indentation**: 2 spaces (no tabs)
- **Quotes**: Single quotes

---

## 🛡 Git Guardrails

Configured in `.claude/settings.json`:

- **Allowed without prompt**: `git status`, `log`, `diff`, `show`, `blame`, `ls-files`, `config`, `remote`
- **Requires confirmation**: `commit`, `push`, `pull`, `merge`, `rebase`, `checkout`, `reset`, `branch`, `tag`, `stash`, `fetch`, `cherry-pick`, `revert`, `rm`, `add`

---

## 🌐 Deployment

### Push to Live

```bash
npm run push
```

### Push as Unpublished (for preview)

```bash
npm run push:unpublished
```

### Pull Latest from Store

```bash
npm run pull
```

---

## 📚 Resources

- [Shopify Theme Documentation](https://shopify.dev/themes)
- [Theme Check Rules](https://shopify.github.io/theme-check/)
- [Liquid Reference](https://shopify.dev/api/liquid)
- [Shopify CLI Commands](https://shopify.dev/themes/tools/cli/commands)

---

## 📄 License

Proprietary — Aroma Magic custom theme.