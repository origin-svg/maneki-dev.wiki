# DotArt File Format

DotArt uses a JSON-based format to store pixel artwork.

The JSON file contains:

- canvas size
- color palette
- pixel data

Example:

{
  "width": 16,
  "height": 16,
  "palette": ["#000000", "#ffffff"],
  "pixels": [...]
}