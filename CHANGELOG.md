# Changelog

## 2.0.0

### Breaking changes

- Requires Magento 2.4.6 or newer, PHP 8.1 or newer and Hyvä Theme 1.3.11 or newer. Use version 1.x for older
  versions.
- Requires `infrangible/m2-catalog-product-swatches` 2.0.
- Handlebars is no longer included. Templates can use the placeholders `{{name}}` and `<%- name %>`, but no Handlebars
  blocks, helpers or unescaped values (`{{{name}}}`).
- The global JavaScript variable `attributesData` is removed.

### Changed

- The layout update only applies to Hyvä themes.
- The value is removed when the selected options no longer leave one variant.
- Numeric values, missing elements and missing templates no longer stop the script.
