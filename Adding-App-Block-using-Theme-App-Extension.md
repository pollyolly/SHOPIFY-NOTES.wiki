### Shopify Partners App Distribution Installation
Project Workspace
```
$mkdir project-folder/
```
Create Shopify App
```
$npm init @shopify/app@latest
```
Create Dev Store if not exists yet
```
$cd my_app_theme_extension/
$shopify app dev
```
Generate extension to be develop
```
$cd my_app_theme_extension/
$npm run generate extension

Name: product-swatch
```
```
my_app_theme_extension/extensions/product-swatch/blocks/product_swatch.liquid
```
<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/generate-theme-app-extension.png" height="300">

Deploy changes
```
$cd my_app_theme_extension/
$shopify app deploy
```

List of app installed. Click the listed application.

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/shopify-partners.png" height="300" />

App distribution. Install the application as Custom Distribution and provide the link to store domain.

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/shopify-partners-distribution.png" height="300" />

Copy the install link and install to your store.

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/shopify-partners-distribution-link.png" height="300" />