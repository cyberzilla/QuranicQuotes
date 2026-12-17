# Quranic Tafsir Quotes Database

## Live Demo
Experience the interactive, multilingual Single Page Application (SPA) directly in your browser:
🌐 **[https://cyberzilla.github.io/QuranicQuotes](https://cyberzilla.github.io/QuranicQuotes)**

## Overview
This repository contains a rich and comprehensive database of 560 Islamic quotes derived from the Tafsir (exegesis) of the Holy Quran, primarily referencing the works of esteemed scholars such as Ibn Kathir and As-Sa'di (with one entry referencing Ibn Taymiyyah's *Majmu' Al-Fatawa* alongside Ibn Kathir).

Spanning the entirety of the Quran from Surah Al-Fatihah (Juz 1) to Surah An-Nas (Juz 30), this collection was thoughtfully curated to serve as the core content for a daily reminder widget application.

## Available Languages
The database is fully localized and available in three languages to reach a wider audience:
- **Indonesian (ID):** Primary reflections and wisdom.
- **Arabic (AR):** Original script or related thematic Arabic text.
- **English (EN):** Global accessible translations and reflections.

## Data Formats & Structure
The data is provided in two formats for maximum flexibility:

### 1. JSON Format
Ideal for web and mobile applications using NoSQL or direct object mapping. Two equivalent schemas are provided:

- **Main JSON files (`id-quotes.json`, `en-quotes.json`, `ar-quotes.json`):** Array of objects with fields `id`, `quotes`, and `reference`.
- **Direct/Bonjour-compatible JSON files (`direct/*.json`):** Array of objects with fields `author` (reference) and `content` (quote text).

You can directly fetch the raw data from the `direct/` endpoint links:

- **Indonesian:** [https://cyberzilla.github.io/QuranicQuotes/direct/id-quotes.json](https://cyberzilla.github.io/QuranicQuotes/direct/id-quotes.json)
- **Arabic:** [https://cyberzilla.github.io/QuranicQuotes/direct/ar-quotes.json](https://cyberzilla.github.io/QuranicQuotes/direct/ar-quotes.json)
- **English:** [https://cyberzilla.github.io/QuranicQuotes/direct/en-quotes.json](https://cyberzilla.github.io/QuranicQuotes/direct/en-quotes.json)

### 2. SQLite Database (`quotes.sqlite`)
A relational database file ready for production use (`quotes` table with composite `PRIMARY KEY (id, lang)`). The table structure is as follows:

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `id` | TEXT | Quote identifier (`'1'` through `'560'`). Use `CAST(id AS INTEGER)` when sorting numerically. |
| `lang` | TEXT | Language code (`'id'`, `'ar'`, or `'en'`). |
| `quote` | TEXT | The core message or spiritual reflection. |
| `reference` | TEXT | Surah name, verse number, and Tafsir source. |

## Content Description
The quotes within this database are contextualized reflections extracted from classical Tafsir. They cover a wide array of life aspects, including:
- **Aqidah (Faith & Creed):** Reminders of Allah's oneness and His majestic attributes.
- **Akhlaq (Morality & Character):** Advice on patience, sincerity, and humility.
- **Mu'amalah (Social Interactions):** Guidance on kindness to parents, orphans, and neighbors.
- **Tazkiyatun Nafs (Purification of the Soul):** Admonitions about the fleeting nature of the world.

## Use Cases
This dataset is perfectly suited for:
- Daily Islamic reminder widgets (iOS/Android).
- Multilingual automated bots for Telegram, WhatsApp, or Discord.
- Social media content automation for spiritual reminders.
- Personal reflection and journaling applications.

## Acknowledgment
May this collection serve as a continuous charity (*Sadaqah Jariyah*). We hope that these timeless words of wisdom bring immense spiritual benefit, comfort, and guidance to all users across different languages.