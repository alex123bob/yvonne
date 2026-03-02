# 📚 HTML Pages Directory

Simple static HTML page collection with auto-generated index.

## 📁 Structure

```
📂 yvonne/
├── 📄 index.html          ← Main navigation page (static, edit freely)
├── 📄 page-list.js        ← Auto-generated page list (don't edit)
├── 🔧 generate.sh         ← Generator script
└── 📂 pages/              ← Put all your HTML pages here
    ├── balabala.html
    ├── elsa.html
    └── (add more...)
```

## 🚀 Usage

### Add a New Page

1. Create your HTML file in the `pages/` folder:
   ```bash
   cp my-page.html pages/
   ```

2. Run the generator:
   ```bash
   ./generate.sh
   ```

3. Done! Open `index.html` to see your new page listed.

### Deploy

Before deploying to your server, always run:

```bash
./generate.sh
```

Then upload all files to your server.

## ⚙️ How It Works

1. **`generate.sh`** scans the `pages/` folder for all `.html` files
2. Extracts the `<title>` and `<meta name="description">` from each file
3. Generates `page-list.js` with the page data
4. **`index.html`** loads `page-list.js` and displays the links

## 🎨 Customization

### Customize the Index Page

Edit `index.html` directly - it's a static template that won't be overwritten.

### Add Metadata to Your Pages

In your HTML files, add these tags for better display:

```html
<!DOCTYPE html>
<html>
<head>
    <title>📖 My Page Title</title>
    <meta name="description" content="A brief description of this page">
</head>
<body>
    ...
</body>
</html>
```

The generator will automatically extract these values.

## 🔄 Integration

### npm script (if you use package.json)

```json
{
  "scripts": {
    "build": "./generate.sh",
    "deploy": "npm run build && <your deploy command>"
  }
}
```

### Git pre-commit hook

Auto-generate before every commit:

```bash
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash
./generate.sh
git add page-list.js
EOF

chmod +x .git/hooks/pre-commit
```

### CI/CD (GitHub Actions, GitLab CI, etc.)

```yaml
- name: Generate page list
  run: ./generate.sh

- name: Deploy
  run: <deploy command>
```

## 📝 Notes

- Only HTML files in `pages/` are included (not in subfolders)
- `page-list.js` is auto-generated - don't edit it manually
- `index.html` stays unchanged - edit freely
- The script requires Node.js (for HTML parsing)

## 🛠️ Troubleshooting

**Script fails with "command not found":**
```bash
chmod +x generate.sh
```

**No pages found:**
- Make sure HTML files are in the `pages/` folder (not root)
- Check that files end with `.html`

**Pages not showing:**
- Run `./generate.sh` after adding new files
- Check browser console for errors
- Make sure `page-list.js` exists
