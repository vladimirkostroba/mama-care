# Database

Database `pump-mom`, schema version 1. Tables: children, foods, introductions, feedings, events, recipes, favorites, settings. Each has a stable string ID (settings use key). Child references are stored on introductions/feedings/events; food references are stored on introductions/feedings; favorites reference recipes. Indexed fields support lookups by date, child, food, category, age, and recipe. Upgrade schema via Dexie version increments.

Schema v2 adds `allergens` (allergen definitions), `allergenIntroductions` (child/allergen/food observation log indexed by child, allergen and date), and `digestionEntries` (date-indexed stool observations with 1–7 consistency and foods noted). The v2 migration adds stores without clearing existing v1 records.
