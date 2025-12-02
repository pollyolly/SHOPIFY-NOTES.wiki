### Shopify Partners App Distribution Installation
Project Workspace
```
$mkdir project-folder/
```
Create Shopify App
```
$npm init @shopify/app@latest
```

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/generate-theme-extension-reactapp.png" height="300">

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

Deploy changes to online app into Dev Dashboard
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

```
Take Note: Shopify App Distribution. When choosing distribution this cant be undone. You need to re-install the app to change this.
           Public Distribution - You have to pay $19 one time store registration. This will be listed to Shopify store as Public.
           Custom Distribution - You can share the app distribution to one organization only.
```

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/shopify-app-distribution.png" height="300" />