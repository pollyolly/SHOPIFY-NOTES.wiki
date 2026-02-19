### Theme Settings: Product information
Product Page - Settings

[Sample Settings](https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/product-page-settings.png)
```
Product information:
   Width: Medium
  Layout: Thumbnail
```
Banner - Prevent image to resize
```
Height: Adapt to first image
```
### App
Judge Me - Settings
```
Cards Carousel:
  Reviews selection: Custom products
    Select products: Choose products
        Star Rating: 3 - 5 star only
  No image fallback: Product image
       Image ration: 4:3
Average rating text: disabled
```
Search and Discovery (Related Products)
```
Recommendation: Add Recommendation
```
### Fulfillment
Products - Settings (Product not showing on collection)
```
Products: 
  In Shopify check Product -> Publishing: Online Store, Point of Sale, Inbox
```
Price - Settings (Compare Price not showing)
```
  In AutoDS check Products -> Edit -> Variants -> Edit -> Compare Price: Set Percentage (i.e. 80)
```
### Custom Liquid Block
Payment Icons
```
<div class="payment-icons-wrapper">
  <p style="font-size: 14px; color: #555;">Secure payments with:</p>
  <ul style="display: flex; gap: 10px; list-style: none; padding: 0; margin: 0;">
    {%- for type in shop.enabled_payment_types -%}
      <li>
        {{ type | payment_type_svg_tag: class: 'icon icon--full-color' }}
      </li>
    {%- endfor -%}
  </ul>
</div>
```
Stock Quantity
```
Add in Product Information -> Block-> Inventory Status
```
Display Shipping Fee on Product page
```
{% assign prod_price = product.price_max | money_without_currency | plus: 0 %}
{% if prod_price >= 300.00 %}
Free Shipping on total purchase above 300 SAR
{% else %}
Shipping Fee is 25 SAR
{% endif %}
```
Display (9 People are viewing this right now)
```
min = 0
max = 100
diff = max | minus: min
"now" | date: "%N" -> "now" current date convert into 9 digit number sample 928616331
"now" | date: "%N" | modulo: diff -> divide 928616331 / 100 = 9286163.31 then get remainder 31
"now" | date: "%N" | modulo: diff | plus: min -> plus 0. 0 + 31 = 31
```
```
{%- assign min = 0 -%}
{%- assign max = 100 -%}
{%- assign diff = max | minus: min -%}
{%- assign random_number = "now" | date: "%N" | modulo: diff | plus: min -%} 
<span><svg style="animation: blinking_effect 1s infinite;vertical-align:middle;" width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
 <path d="M2.42012 12.7132C2.28394 12.4975 2.21584 12.3897 2.17772 12.2234C2.14909 12.0985 2.14909 11.9015 2.17772 11.7766C2.21584 11.6103 2.28394 11.5025 2.42012 11.2868C3.54553 9.50484 6.8954 5 12.0004 5C17.1054 5 20.4553 9.50484 21.5807 11.2868C21.7169 11.5025 21.785 11.6103 21.8231 11.7766C21.8517 11.9015 21.8517 12.0985 21.8231 12.2234C21.785 12.3897 21.7169 12.4975 21.5807 12.7132C20.4553 14.4952 17.1054 19 12.0004 19C6.8954 19 3.54553 14.4952 2.42012 12.7132Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
 <path d="M12.0004 15C13.6573 15 15.0004 13.6569 15.0004 12C15.0004 10.3431 13.6573 9 12.0004 9C10.3435 9 9.0004 10.3431 9.0004 12C9.0004 13.6569 10.3435 15 12.0004 15Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
 </svg> {{ random_number }} People are viewing this right now </span>
```
```
/* assets/base.css */
@keyframes blinking_effect {
  0% { 
    opacity: 1;
  }
  50% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}
```
### Clickable Dropdown Menu
snippets/header-dropdown-menu.liquid
```liquid
{% comment %}
  Renders a standard dropdown style menu for the header.

  Usage:
  {% render 'header-dropdown-menu' %}
{% endcomment %}

<nav class="header__inline-menu">
  <ul class="list-menu list-menu--inline" role="list">
    {%- for link in section.settings.menu.links -%}
      <li>
        {%- if link.links != blank -%}
          <header-menu>
            <details id="Details-HeaderMenu-{{ forloop.index }}">
              <summary
                id="HeaderMenu-{{ link.handle }}"
                class="header__menu-item list-menu__item link focus-inset"
              >
			  	<span onclick="openWindow('{{ link.url }}')"
                  {%- if link.child_active %}
                    class="header__active-menu-item"
                  {% endif %}
                >
				{{- link.title | escape -}}
				</span>
				<!-- a href="{{ link.url }}"
                  {%- if link.child_active %}
                    class="header__active-menu-item"
                  {% endif %}
                >
				{{- link.title | escape -}}
                </a -->

                {{- 'icon-caret.svg' | inline_asset_content -}}
              </summary>
              <ul
                id="HeaderMenu-MenuList-{{ forloop.index }}"
                class="header__submenu list-menu list-menu--disclosure color-{{ section.settings.menu_color_scheme }} gradient caption-large motion-reduce global-settings-popup"
                role="list"
                tabindex="-1"
              >
                {%- for childlink in link.links -%}
                  <li>
                    {%- if childlink.links == blank -%}
                      <a
                        id="HeaderMenu-{{ link.handle }}-{{ childlink.handle }}"
                        href="{{ childlink.url }}"
                        class="header__menu-item list-menu__item link link--text focus-inset caption-large{% if childlink.current %} list-menu__item--active{% endif %}"
                        {% if childlink.current %}
                          aria-current="page"
                        {% endif %}
                      >
                        {{ childlink.title | escape }}
                      </a>
                    {%- else -%}
                      <details id="Details-HeaderSubMenu-{{ link.handle }}-{{ childlink.handle }}">
                        <summary
                          id="HeaderMenu-{{ link.handle }}-{{ childlink.handle }}"
                          class="header__menu-item link link--text list-menu__item focus-inset caption-large"
                        >
						  <span onclick="openWindow('{{ childlink.url }}')">{{ childlink.title | escape }}</span>
					      <!-- a href="{{ childlink.url}}">{{ childlink.title }}</a -->
                          {{- 'icon-caret.svg' | inline_asset_content -}}
                        </summary>
```
### Clickable Drawer Menu
snippets/header-drawer.liquid
```liquid
{% comment %}
  Renders a header drawer menu for mobile and desktop.

  Usage:
  {% render 'header-drawer' %}
{% endcomment %}

<header-drawer data-breakpoint="{% if section.settings.menu_type_desktop == 'drawer' %}desktop{% else %}tablet{% endif %}">
  <details id="Details-menu-drawer-container" class="menu-drawer-container">
    <summary
      class="header__icon header__icon--menu header__icon--summary link focus-inset"
      aria-label="{{ 'sections.header.menu' | t }}"
    >
      <span>
        {{- 'icon-hamburger.svg' | inline_asset_content -}}
        {{- 'icon-close.svg' | inline_asset_content -}}
      </span>
    </summary>
    <div id="menu-drawer" class="gradient menu-drawer motion-reduce color-{{ section.settings.menu_color_scheme }}">
      <div class="menu-drawer__inner-container">
        <div class="menu-drawer__navigation-container">
          <nav class="menu-drawer__navigation">
            <ul class="menu-drawer__menu has-submenu list-menu" role="list">
              {%- for link in section.settings.menu.links -%}
                <li>
                  {%- if link.links != blank -%}
                    <details id="Details-menu-drawer-menu-item-{{ forloop.index }}">
					<summary
                        id="HeaderDrawer-{{ link.handle }}"
                        class="menu-drawer__menu-item list-menu__item link link--text focus-inset{% if link.child_active %} menu-drawer__menu-item--active{% endif %}"
                      >
					    <span onclick="openWindow('{{ link.url }}')">{{ link.title | escape }}</span>
                        <span class="svg-wrapper">
                          {{- 'icon-arrow.svg' | inline_asset_content -}}
                        </span>
                        <span class="svg-wrapper">
                          {{- 'icon-caret.svg' | inline_asset_content -}}
                        </span>
                      </summary>
                      <div
                        id="link-{{ link.handle | escape }}"
                        class="menu-drawer__submenu has-submenu gradient motion-reduce"
                        tabindex="-1"
                      >
                        <div class="menu-drawer__inner-submenu">
                          <button class="menu-drawer__close-button link link--text focus-inset" aria-expanded="true">
                            <span class="svg-wrapper">
                              {{- 'icon-arrow.svg' | inline_asset_content -}}
                            </span>
                            {{ link.title | escape }}
                          </button>
                          <ul class="menu-drawer__menu list-menu" role="list" tabindex="-1">
                            {%- for childlink in link.links -%}
                              <li>
                                {%- if childlink.links == blank -%}
                                  <a
                                    id="HeaderDrawer-{{ link.handle }}-{{ childlink.handle }}"
                                    href="{{ childlink.url }}"
                                    class="menu-drawer__menu-item link link--text list-menu__item focus-inset{% if childlink.current %} menu-drawer__menu-item--active{% endif %}"
                                    {% if childlink.current %}
                                      aria-current="page"
                                    {% endif %}
                                  >
                                    {{ childlink.title | escape }}
                                  </a>
                                {%- else -%}
                                  <details id="Details-menu-drawer-{{ link.handle }}-{{ childlink.handle }}">
                                    <summary
                                      id="HeaderDrawer-{{ link.handle }}-{{ childlink.handle }}"
                                      class="menu-drawer__menu-item link link--text list-menu__item focus-inset"
                                    >
									<!--{{ childlink.title | escape }} -->
									  <span onclick="openWindow('{{ childlink.url }}')">{{ childlink.title | escape }}</span>
									  <span class="svg-wrapper">
                                        {{- 'icon-arrow.svg' | inline_asset_content -}}
                                      </span>
                                      <span class="svg-wrapper">
                                        {{- 'icon-caret.svg' | inline_asset_content -}}
                                      </span>
                                    </summary>
```
### Js and Css
assets/global.js
```js
function openWindow(url){ //Open Link using onclick="openWindow('')"
   window.location.href = url;
}
```
assets/base.css
```css
/* Author: John Mark */
/* Theme Color, Button and Navigation */
.site-nav__link:hover {
   color:#1AA100 !important;
}
.header {
  max-width:1600px !important;
}
.header__menu-item:hover {
   color: #1AA100 !important;
}
button:hover, .button:hover {
   background-color: #1AA100 !important;
   color: #FFFFFF !important;
}
.card__heading > a:hover {
  color: #1AA100 !important;
}
.footer-block__details-content {
  font-size:1.4rem;
}
/* Product Payment Button */
button.shopify-payment-button__button--unbranded {
  font-size: 0rem;
}
.shopify-payment-button__button--unbranded::before {
  content: "Order Now" !important;
  font-size: 1.6rem;
  position: static !important;
}
.shopify-payment-button__button {
  background-color: #1AA100 !important;
}
.shopify-payment-button__button:hover {
  background-color: #181818 !important;
}
.product-form__input--pill input[type=radio]:checked+label { /* Product Variant Button */
  background-color: #1AA100 !important;
}
#shopify-section-template--25390546190623__1770642656549241c2 { /* Join Our Newsletter */
  background-color: #f3f3f3;
}
.price__regular, .price-item--regular { /* Product Price */
  color: #1AA100 !important;
}
/* Product Sale Price */
.price__badge-sale, .price__badge-sold-out {
  background-color:#FF0000 !important;
}
.price-item--last {
  color:#008000 !important;
  font-weight: 600;
}
.badge--bottom-left {
  background-color:#FF0000 !important;
}
/* Product Inventory */
.product__inventory > .svg-wrapper {
  display:none !important;
}
/* Featured Product */
#ProductSubmitButton-template--25390546190623__featured_product_WdGq4D {
  display: none;
}
/* Animations */
@keyframes blinking_effect {
  0% {
    opacity: 1;
  }
  50% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}
/* End */
```