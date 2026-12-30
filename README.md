# Infrangible Catalog Product Swatches Hyvä

Shows the attribute values of the selected variant of configurable products, as provided by
`infrangible/m2-catalog-product-swatches`, in stores with a Hyvä theme.

## How it works

- As soon as the selected options leave one variant, the value of each attribute is rendered with its template into the
  element of its selector; otherwise the element is emptied.
- Templates are elements with the ID of the attribute, for example `<script type="text/x-magento-template" id="...">`.
  `{{name}}` and `<%- name %>` are replaced with the escaped value of `attributeId`, `attributeCode`,
  `attributeCodeClass`, `attributeValue` or `attributeValueClass`.
- Layout changes are in `hyva_` layout handles, so stores with other themes in the same installation are not affected.
- Inline scripts are registered with the Content Security Policy of Hyvä, so the module also works with the CSP
  version of the theme.

## Configuration

The module has no settings of its own, it uses the ones of `infrangible/m2-catalog-product-swatches`.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-catalog-product-swatches` 2.0

## Installation

```bash
composer require infrangible/m2-catalog-product-swatches-hyva
bin/magento module:enable Infrangible_CatalogProductSwatchesHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Catalog Product Swatches Hyvä is licensed under the MIT License - see the LICENSE file for details.
