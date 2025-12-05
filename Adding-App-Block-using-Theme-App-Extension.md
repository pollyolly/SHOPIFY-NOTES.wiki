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

<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/generate-theme-app-extension.png" height="300">

my_app_theme_extension/extensions/product-swatch/assets/product-swatch.js

```
const current_prod = window.location.href;
document.querySelectorAll(`#product-swatch a > img`).forEach(elem =>{ 
    if(elem.getAttribute('data-val') == current_prod){
        elem.classList.add("product-swatch-active");
    }    
});
```
my_app_theme_extension/extensions/product-swatch/assets/product-swatch.css
```
.product-link {
  text-decoration:none !important;
  margin-right:10px
}
.product-swatch-active {
  border: 1px solid #000 !important;
}
```
my_app_theme_extension/extensions/product-swatch/blocks/product_swatch.liquid
```
{% schema %}
{
    "name": "Product Swatch",
    "target": "section",
    "settings":[],
}
{% endschema %}
{{ 'product-swatch.css' | asset_url | stylesheet_tag }}
{{ 'product-swatch.js' | asset_url | javascript_tag }}
<div class="flex" id="product-swatch">
        {% assign prod_title = product.metafields.custom.product_title %}
        {% assign prod_links = product.metafields.custom.product_links %}
        {% assign prod_images = product.metafields.custom.product_images %}
        {% assign prod_shape = product.metafields.custom.product_shape %}
        {% assign links = prod_links | split: "," %}
        {% assign images = prod_images | split: "," %}
        <p>{{ prod_title }}</p>
        {% for item in links -%} 
            <a href="{{ shop.url | append :item | strip_newlines }}" class="product-link">
                {% if prod_shape == "circle" %}
                <img src="{{ "https://cdn.shopify.com" | append: images[forloop.index0] | strip_newlines }}" data-val="{{ shop.url | append:item | strip_newlines }}" height="60" width="60" style="border-radius:50%;border:1px solid #ccc;" />
                {% endif %}
                {% if prod_shape == "square" %}
                    <img src="{{ "https://cdn.shopify.com" | append: images[forloop.index0] | strip_newlines }}" data-val="{{ shop.url | append:item | strip_newlines }}" height="60" width="60" style="border:1px solid #ccc;"/>

                {% endif %}
            </a>
        {%- endfor %}
</div>
```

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