# 🌍 Beyond Mines Translations

Community translations for Beyond Mines Minecraft modpacks.

## 📖 Overview

This repository contains all translations for the Beyond Mines Minecraft modpack series. We welcome community contributions to make Beyond Mines accessible to players around the world!

## 🗂️ Structure

```
locales/
├── en_us/          # English (US)
├── de_de/          # German
├── es_es/          # Spanish
├── fr_fr/          # French
└── ru_ru/          # Russian
```

Each language directory contains:
- `common.json` - Common UI strings and messages
- `items.json` - Item names and descriptions
- `blocks.json` - Block names and descriptions
- `quests.json` - Quest titles and descriptions
- `gui.json` - GUI elements and interface text
- `tooltips.json` - Tooltips and help text

## 🚀 Getting Started

### Contributing a Translation

1. Fork this repository
2. Choose a language from the `locales/` directory
3. Edit the JSON files with your translations
4. Test your translations locally
5. Submit a Pull Request

### Adding a New Language

1. Copy the `templates/language-template.json` file
2. Create a new directory in `locales/` with the language code (e.g., `pt_br` for Brazilian Portuguese)
3. Create all required JSON files using the template
4. Fill in your translations
5. Submit a Pull Request

## 📝 Translation Guidelines

- Keep the original meaning and context
- Maintain formatting tags (e.g., `%s`, `{0}`, etc.)
- Use appropriate terminology for Minecraft
- Be consistent with existing translations
- Test your translations in-game when possible

## 🔧 File Format

All translation files use JSON format:

```json
{
  "key.name": "Translated text",
  "another.key": "Another translation"
}
```

## 🤝 Community

- Report issues with translations via GitHub Issues
- Discuss translations in our community Discord
- Help review other contributors' translations

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⭐ Credits

Thanks to all our contributors who help make Beyond Mines accessible to players worldwide!