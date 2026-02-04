### Note
- Changes in Shopify Theme using the **Theme Settings and Sections** are also saved in the Theme File Settings in the Theme.
- You should always save the latest Theme Changes if you are using CLI.
### Install Shopify Theme CLI 
```
$npm install -g @shopify/cli@latest
```
### Pull Theme from Shopify (For Local Development)
```
$cd jmr-dev.myshopify.com/
$shopify theme pull --store=jmr-dev.myshopify.com
```
```
You will be redirected to shopify login
```
### Push Theme in Shopify (After Update)
```
$cd jmr-dev.myshopify.com/
$shopify theme push

or 

$shopify theme push --unpublished
```
### Run Theme in Local Browser
```
$cd jmr-dev.myshopify.com/
$shopify theme serve
```
### Shopify Cli
```
https://shopify.dev/docs/api/shopify-cli/theme/theme-check
```
### Shopify Theme Skeleton
```
https://github.com/shopify/skeleton-theme
```
