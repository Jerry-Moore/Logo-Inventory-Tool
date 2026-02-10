## Data Schema

### assets.json
- **id**: Unique identifier for the icon
- **name**: Display name
- **category**: Category ID (matches categories.json)
- **svgCode**: Complete SVG markup
- **tags**: Array of searchable keywords
- **dateAdded**: ISO 8601 timestamp
- **useCount**: Number of times icon was copied

### categories.json
- **id**: Unique category identifier
- **name**: Display name
- **description**: Category description
- **color**: Hex color code for UI
- **count**: Number of assets in category

## Usage

This data is fetched by the Logo Inventory Tool application to populate the icon grid and provide search/filter functionality.

## Last Updated
2026-02-10
