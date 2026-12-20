# SCODEVIA demonstration

[← Presentation](../../README.en.md) · [Українська](../demo.md) · **English**

These are **actual prototype screenshots from 13 December 2026**, not generated visualizations. The screens show the test Sales form and synthetic data; the English-language test interface is preserved as captured.

## 1. Designer — managed form editor

![Designer: Sales form editor, attributes, preview and property inspector](../../assets/screenshots/sales-designer.webp)

The editor shows the form tree, attributes, preview and property inspector. The selected Quantity field displays its type, precision, formatting and a test value.

## 2. Preview

![Sales form preview without operational business data](../../assets/screenshots/sales-preview.webp)

The preview displays the structure of fields and tabular sections and their bindings. This demonstrates the form in development, not a standalone production workflow.

## 3. Client — document line editing

![Quantity editing in a test document's tabular section](../../assets/screenshots/sales-cell-edit.png)

The first line's quantity is changed in Client, demonstrating tabular form interaction.

## 4. Client — recalculation result

![Sales document after amount recalculation](../../assets/screenshots/sales-client-recalculated.png)

After processing the change, the first line amount is 4,294.00 and the document total is 10,494.00. This is a specific calculation test; the screenshot does not demonstrate full coverage of all managed-form rules and events.

## StockDemo test configuration

The separate public repository [StockDemo](https://github.com/d0codesoft/StockDemo) contains an inventory configuration sample used to verify Git installation, catalogs and documents, posting and configuration updates.

Demonstrating the actual platform requires an appropriate SCODEVIA test build. This public presentation does not contain the platform distribution or its source code.
