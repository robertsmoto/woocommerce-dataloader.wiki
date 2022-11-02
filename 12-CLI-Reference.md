This is an overview of how to use the WP WC CLI. It covers Categories, Tags, Attributes, Simple and Variable Products including images.

[WordPress CLI Reference](https://developer.wordpress.org/cli/commands/)

[WooCommerce CLI Reference](https://github.com/woocommerce/woocommerce/wiki/WC-CLI-Commands)


# CATEGORIES

`$ wp wc product_cat create --user=robertsmoto --path='/var/www/html' --name='Sneakers' --slug='sneakers' --parent='21' --description='This is description of sneakers.' --image='{"id":"203"}'`

**note:** If you want to use an image, this function does not upload and 
sideload them. You must specify an id of a previously uploaded image. 
The function works perfectly as written above. It retured

**Success: Created product_cat 66.**

`$ wp wc product_cat get 66 --user=robertsmoto --path='/var/www/html'`

field | value
------|------
id | 66
name | Sneakers
slug | sneakers
parent | 21
description | This is description of sneakers.
display | default 
image | {"id":203, "date_created":"2021-04-03T13:48:36", "date_created_gmt":"2021-04-03T13:48:36", "date_modified":"2021-04-03T13:48:36", "date_modified_gmt":"2021-04-03T13:48:36", "src":"/image_directory/sneaker.jpg", "title":"sneaker", "alt":""} 

Using these built-in functions, we can create and update categories 
(one-way preferrably) if needed.

# TAGS

`$ wp wc product_tag create --user=robertsmoto --path='/var/www/html' --name='Test Product Tag' --slug='test-product-tag' --description='This is the description.'`

**Success: Created product_tag 67.**

`$ wp wc product_tag list --user=robertsmoto --path='/var/www/html'`

| id | name             | slug             | description              | count |
|----|------------------|------------------|--------------------------|-------|
| 24 | Tag1             | tag1             |                          | 0     |
| 25 | Tag2             | tag2             |                          | 0     |
| 26 | Tag3             | tag3             |                          | 0     |
| 67 | Test Product Tag | test-product-tag | This is the description. | 0     |

# ATTRIBUTES

`$ wp wc product_attribute create --user=robertsmoto --path='/var/www/html' --name="Men's Shoe Sizes" --slug='men-shoe-sizes' --type='select' --order_by='menu_order'`

**Success: Created product_attribute 5.**

`$ wp wc product_attribute list --user=robertsmoto --path='/var/www/html'`

| id | name                 | slug                 | type   | order_by   | has_archives |
|----|----------------------|----------------------|--------|------------|--------------|
| 2  | Colors               | pa_colors            | select | name       |              |
| 6  | Dámska EU Shoe Sizes | pa_damska-shoe-sizes | select | menu_order | 1            |
| 7  | Pánska EU Shoe Sizes | pa_panska-shoe-sizes | select | menu_order | 1            |
| 1  | Sizes                | pa_sizes-standard    | select | menu_order |              |
| 3  | Waist-cm             | pa_waist-cm          | select | name       |              |


# ATTRIBUTE TERMS


`$ wp wc product_attribute_term create 5 --user=robertsmoto --path='/var/www/html' --name='UK 44' --slug='men-shoe-uk-44' --description='' --menu_order='0'`

`$ wp wc product_attribute_term create 5 --user=robertsmoto --path='/var/www/html' --name='UK 45' --slug='men-shoe-uk-45' --description='' --menu_order='1'`

`$ wp wc product_attribute_term create 5 --user=robertsmoto --path='/var/www/html' --name='UK 46' --slug='men-shoe-uk-46' --description='' --menu_order='2'`

`$ wp wc product_attribute_term create 5 --user=robertsmoto --path='/var/www/html' --name='UK 47' --slug='men-shoe-uk-47' --description='' --menu_order='3'`

`$ wp wc product_attribute_term create 5 --user=robertsmoto --path='/var/www/html' --name='UK 48' --slug='men-shoe-uk-48' --description='' --menu_order='4'`

`$ wp wc product_attribute_term create 5 --user=robertsmoto --path='/var/www/html' --name='UK 49' --slug='men-shoe-uk-49' --description='' --menu_order='5'`

**Success: Created product_attribute_term 68 ... 73**

`$ wp wc product_attribute_term list 5 --user=robertsmoto --path='/var/www/html'`

| id | name  | slug           | description | menu_order | count |
|----|-------|----------------|-------------|------------|-------|
| 68 | UK 44 | men-shoe-uk-44 |             | 0          | 0     |
| 69 | UK 45 | men-shoe-uk-45 |             | 1          | 0     |
| 70 | UK 46 | men-shoe-uk-46 |             | 2          | 0     |
| 71 | UK 47 | men-shoe-uk-47 |             | 3          | 0     |
| 72 | UK 48 | men-shoe-uk-48 |             | 4          | 0     |
| 73 | UK 49 | men-shoe-uk-49 |             | 5          | 0     |


# BRANDS
*-- WILL PROBABLY USE THE WP FILTERS PLUGIN*

Will be easiest to enter these manually. Store wc_term_id in TABAT table, then we can set brands to products automatically.

Needed:
--name --slug --parent_brand --description --logo(set to thumbnail) --banner(unsure of size) --link

Then associate with post using:
`$ wp post term set 78 pwb-brand %s --path=%s --user=%s"`


# VARIABLE PRODUCTS

Is similar to adding a new product, except type='variable' instead of type='simple'.
Also, need to associate --attributes and --variations to each post. AND Yes, this means that these need to be constructed before the product can be added. For example:

| key | value |
|-----|-------|
| attributes            |[{"id":2,"name":"Colors","position":0,"visible":true,"variation":true,"options":["Black","Blue","Red"]},{"id":3,"name":"Waist-cm","position":1,"visible":true,"variation":true,"options":["76cm - 84cm","84cm - 91.5cm","91.5cm - 99 cm"]},{"id":4,"name":"Inseam-cm","position":2,"visible":true,"variation":true,"options":["81cm","84cm","86cm"]}] |

Take a look at the attibutes above. *id:2 Colors is visible:true and variation:true*. This means that you will see the entire list on the products page (visible:true) and that the selected options will be used as varations. In this example we are only using three colors: Black, Blue and Red -- although -- the colors attribute could contain thousands of colors. Think about the visible:true, variation:true as mentioned. Would you want a list of 1000 colors listed on the product page when only 3 were being used? Do you want to create a separate attribute container for different manufacturer's colors? It's up to you how to organize it, but keep in mind we need the wc_id and the information above when associating these attributes/options to a variable product. Also, attributes can be associated to both simple and variable products and NOT be used as variations if variation:false. This would give you the opportunity to list attributes on the product page for the consumer's information only.

| key | value |
|-----|-------|
| variations  | [172,173,174,175,176,177,178,179,180,181,182,183,184,185,186,187,188,189,190,191,192,193,194,195,196,197,198]   |


Interestingly, variations are wp_posts id's. They are associated by inheritance. We definitely don't want to be doing this manually. We will create a variable product then create each varition using the variable product id.

# FIRST CREATE THE VARIABLE PRODUCT

`$ wp wc product create --user=robertsmoto --path='/var/www/html' --name="Test product" --slug='test-product' --type='variable' --status='publish' --featured=false --catalog_visibility='visible' --description="This is the long description of the super duper women's shoe. Notice the double quotes around the string to make sure words like *don't* don't escape the quote." --short_description="And this is the short description which will show on summary pages." --sku='test-product' --regular_price='32' --manage_stock=false --in_stock=true --backorders='no' --sold_individually=1 --weight='2.5' --dimensions='{"length":"20","width":"30","height":"5"}' --reviews_allowed=0 --categories='[{"id":"22"},{"id":"23"}]' --tags='[{"id":"24"},{"id":"25"}]' --attributes='[{"id":"6","position":"0","visible":true,"variation":true,"options":["38","39","40"]}]'`


Note: I didn't use these flags in the previous example:
--sale_price
--date_on_sale_from
--date_on_sale_to
--shipping_class
--tax_status
--tax_class
--upsell_ids
--cross_sell_ids
--parent_id
--purchase_note
--meta_data

**Success: Created product 238.**

## import images
Note: add `sudo -u www-data` before these commands. Need these privlidges to create directories and write files.

`$ sudo -u www-data wp media import "/home/huckfinn/uploads/2021/IMG_20210329_134743.jpg" --user=robertsmoto --path='/var/www/html' --title="Image Title" --alt="Alt description of image." --desc="Image description here."`

`$ sudo -u www-data wp media import "/home/huckfinn/uploads/2021/IMG_20210329_135037.jpg" --user="robertsmoto" --path="/var/www/html" --title="Image Title" --alt="Alt description of image." --desc="Image description here."`

**Success: Imported images 239, 240**

## add images to post
`$ wp wc product update 238 --user=robertsmoto --path='/var/www/html' --images='[{"id":"239"},{"id":"240"}]'`

**Success: Updated product 238.**

## create each variation and add to post 238.

`$ wp wc product_variation create 238 --user=robertsmoto --path='/var/www/html' --description="variation options sizes" --sku='w-sh-var-38' --regular_price='30.34' --visible=true --manage_stock=false --in_stock=true --backorders='no' --attributes='[{"id":"6","option":"38"}]'`

`$ wp wc product_variation create 238 --user=robertsmoto --path='/var/www/html' --description="variation options sizes" --sku='w-sh-var-39' --regular_price='30.34' --visible=true --manage_stock=false --in_stock=true --backorders='no' --attributes='[{"id":"6","option":"39"}]'`

`$ wp wc product_variation create 238 --user=robertsmoto --path='/var/www/html' --description="variation options sizes" --sku='w-sh-var-40' --regular_price='30.34' --visible=true --manage_stock=false --in_stock=true --backorders='no' --attributes='[{"id":"6","option":"40"}]'`

*Success: Created [248,249,250]*


# SIMPLE & VARIABLE PRODUCT EXAMPLES
These are summaries to get a basic idea.

`$ wp wc product_attribute get 1 --user=robertsmoto --path='/var/www/html'`

| Field        | Value             |
|--------------|-------------------|
| id           | 1                 |
| name         | Sizes             |
| slug         | pa_sizes-standard |
| type         | select            |
| order_by     | menu_order        |
| has_archives | false             |


`$ wp wc product_attribute_term list 1 --user=robertsmoto --path='/var/www/html'`

| id | name     | slug     | description | menu_order | count |
|----|----------|----------|-------------|------------|-------|
| 36 | 2X-Large | 2x-large |             | 0          | 1     |
| 34 | Large    | large    |             | 0          | 2     |
| 33 | Medium   | medium   |             | 0          | 2     |
| 32 | Small    | small    |             | 0          | 1     |
| 35 | X-Large  | x-large  |             | 0          | 1     |


## Simple Product
`$ wp wc product get 78 --user=robertsmoto --path='/var/www/html'`

Simple Product Shoe

| Field                 | Value                     |
|-----------------------|---------------------------|
| id                    | 78                        |
| name                  | Nice Red Shoes Title      |
| slug                  | dress-2-level-variation   |
| type                  | simple                    |
| status                | publish                   |
| sku                   | sku1234                   |
| price                 | 33.48                     |
| attributes            | []                        |
| default_attributes    | []                        |
| variations            | []                        |


## 1-Level Variation Shirt
4 sizes = 4 variations

| Field                 | Value                     |
|-----------------------|---------------------------|
| id                    | 123                                                                          |
| name                  | Shirt 1-Level Variation                                                      |
| type                  | variable                                                                     |
| status                | publish                                                                      |
| sku                   | gr-shirt                                                                     |
| price                 | 23                                                                           |
| attributes            | [{"id":1,"name":"Sizes","position":0,"visible":true,"variation":true,"option |
|                       | s":["Small","Medium","Large","X-Large","2X-Large"]}]                         |
| default_attributes    | []                                                                           |
| variations            | [142,143,144,145,146]                                                        |
| grouped_products      | []                                                                           |


## 2-Level Variation Dress
2 colors x 2 sizes = 4 variations

| Field                 | Value       |
|-----------------------|-------------|
| id                    | 147                                                                          |
| name                  | Dress 2-Level Variation                                                      |
| type                  | variable                                                                     |
| sku                   | gr-dress                                                                     |
| price                 | 25                                                                           |
| attributes            | [{"id":2,"name":"Colors","position":0,"visible":false,"variation":true,"opti |
|                       | ons":["Green","Yellow"]},{"id":1,"name":"Sizes","position":1,"visible":false |
|                       | ,"variation":true,"options":["Medium","Large"]}]                             |
| default_attributes    | []                                                                           |
| variations            | [163,164,165,166]                                                            |
| grouped_products      | []                                                                           |


## 3-Level Variation Pants
3 colors x 3 waist sizes x 3 inseam sizes = 27 variations

| Field                 | Value       |
|-----------------------|-------------|
| id                    | 151                                                                          |
| name                  | Pants 3-Level Variation                                                      |
| type                  | variable                                                                     |
| sku                   | gr-pants                                                                     |
| price                 | 27                                                                           |
| attributes            | [{"id":2,"name":"Colors","position":0,"visible":true,"variation":true,"optio |
|                       | ns":["Black","Blue","Red"]},{"id":3,"name":"Waist-cm","position":1,"visible" |
|                       | :true,"variation":true,"options":["76cm - 84cm","84cm - 91.5cm","91.5cm - 99 |
|                       | cm"]},{"id":4,"name":"Inseam-cm","position":2,"visible":true,"variation":tru |
|                       | e,"options":["81cm","84cm","86cm"]}]                                         |
| default_attributes    | []                                                                           |
| variations            | [172,173,174,175,176,177,178,179,180,181,182,183,184,185,186,187,188,189,190 |
|                       | ,191,192,193,194,195,196,197,198]                                            |
| grouped_products      | []                                                                           |


# SIMPLE PRODUCT EXAMPLE
*Complete output.*


| Field                 | Value       |
|-----------------------|-------------|
| id                    | 78                                                                           |
| name                  | Nice Red Shoes Title                                                         |
| slug                  | nice-shoes-slug                                                              |
| permalink             | https://kuhnekt.me/product/nice-shoes-slug/                                  |
| date_created          | 2021-03-31T11:04:17                                                          |
| date_created_gmt      | 2021-03-31T11:04:17                                                          |
| date_modified         | 2021-04-03T05:23:06                                                          |
| date_modified_gmt     | 2021-04-03T05:23:06                                                          |
| type                  | simple                                                                       |
| status                | publish                                                                      |
| featured              | true                                                                         |
| catalog_visibility    | visible                                                                      |
| description           | <p>These are the best red shoes ever. Long Description.</p>                  |
| short_description     | <p>Red shoes that look great. Short Description.</p> |
| sku                   | sku1234                                                                      |
| price                 | 33.48                                                                        |
| regular_price         | 33.48                                                                        |
| sale_price            |                                                                              |
| date_on_sale_from     | null                                                                         |
| date_on_sale_from_gmt | null                                                                         |
| date_on_sale_to       | null                                                                         |
| date_on_sale_to_gmt   | null                                                                         |
| on_sale               | false                                                                        |
| purchasable           | true                                                                         |
| total_sales           | 0                                                                            |
| virtual               | false                                                                        |
| downloadable          | false                                                                        |
| downloads             | []                                                                           |
| download_limit        | -1                                                                           |
| download_expiry       | -1                                                                           |
| external_url          |                                                                              |
| button_text           |                                                                              |
| tax_status            | taxable                                                                      |
| tax_class             |                                                                              |
| manage_stock          | false                                                                        |
| stock_quantity        | null                                                                         |
| in_stock              | true                                                                         |
| backorders            | no                                                                           |
| backorders_allowed    | false                                                                        |
| backordered           | false                                                                        |
| sold_individually     | true                                                                         |
| weight                | 12                                                                           |
| dimensions            | {"length":"20","width":"30","height":"5"}                                    |
| shipping_required     | true                                                                         |
| shipping_taxable      | true                                                                         |
| shipping_class        |                                                                              |
| shipping_class_id     | 0                                                                            |
| reviews_allowed       | false                                                                        |
| average_rating        | 0.00                                                                         |
| rating_count          | 0                                                                            |
| upsell_ids            | []                                                                           |
| cross_sell_ids        | []                                                                           |
| parent_id             | 0                                                                            |
| purchase_note         |                                                                              |
| categories            | [{"id":21,"name":"Shoes","slug":"shoes"},{"id":23,"name":"Women's Shoes","sl |
|                       | ug":"shoes-women"}]                                                          |
| tags                  | []                                                                           |
| images                | [{"id":116,"date_created":"2021-04-01T15:54:07","date_created_gmt":"2021-04- |
|                       | 01T15:54:07","date_modified":"2021-04-01T15:54:07","date_modified_gmt":"2021 |
|                       | -04-01T15:54:07","src":"https:\/\/togmedia.fra1.cdn.digitaloceanspaces.com\/ |
|                       | wp-content\/uploads\/2021\/04\/IMG_20210329_134823-6.jpg","name":"Nice Brown |
|                       |  Shoes Title","alt":"Brown shoes that look great. Short Description.","posit |
|                       | ion":0},{"id":117,"date_created":"2021-04-01T15:54:12","date_created_gmt":"2 |
|                       | 021-04-01T15:54:12","date_modified":"2021-04-01T15:54:12","date_modified_gmt |
|                       | ":"2021-04-01T15:54:12","src":"https:\/\/togmedia.fra1.cdn.digitaloceanspace |
|                       | s.com\/wp-content\/uploads\/2021\/04\/IMG_20210329_135037-6.jpg","name":"Nic |
|                       | e Brown Shoes Title","alt":"Brown shoes that look great. Short Description." |
|                       | ,"position":1},{"id":118,"date_created":"2021-04-01T15:54:16","date_created_ |
|                       | gmt":"2021-04-01T15:54:16","date_modified":"2021-04-01T15:54:16","date_modif |
|                       | ied_gmt":"2021-04-01T15:54:16","src":"https:\/\/togmedia.fra1.cdn.digitaloce |
|                       | anspaces.com\/wp-content\/uploads\/2021\/04\/IMG_20210329_134743-6.jpg","nam |
|                       | e":"Nice Brown Shoes Title","alt":"Brown shoes that look great. Short Descri |
|                       | ption.","position":2},{"id":119,"date_created":"2021-04-01T15:54:21","date_c |
|                       | reated_gmt":"2021-04-01T15:54:21","date_modified":"2021-04-01T15:54:21","dat |
|                       | e_modified_gmt":"2021-04-01T15:54:21","src":"https:\/\/togmedia.fra1.cdn.dig |
|                       | italoceanspaces.com\/wp-content\/uploads\/2021\/04\/IMG_20210329_134954-10.j |
|                       | pg","name":"Nice Brown Shoes Title","alt":"Brown shoes that look great. Shor |
|                       | t Description.","position":3}]                                               |
| attributes            | []                                                                           |
| default_attributes    | []                                                                           |
| variations            | []                                                                           |
| grouped_products      | []                                                                           |
| menu_order            | 0                                                                            |
| price_html            | <span class="woocommerce-Price-amount amount"><bdi>33,48&nbsp;<span class="w |
|                       | oocommerce-Price-currencySymbol">&euro;</span></bdi></span>                  |
| related_ids           | []                                                                           |
| meta_data             | [{"id":166,"key":"_primary_term_pwb-brand","value":"17"},{"id":167,"key":"_p |
|                       | rimary_term_product_cat","value":"21"}]                                      |
| brands                | [{"id":18,"name":"Gucci","slug":"gucci"}]                                    |


## IMAGES

The Woo CLI seems to allow ssh connection for uploading of media. I'll try this out to see if we can simplify the process.

`$ wp media image-size --user=robertsmoto --path='/var/www/html'`

| name                          | width | height | crop | ratio |
|-------------------------------|-------|--------|------|-------|
| full                          |       |        | N/A  | N/A   |
| 2048x2048                     | 2048  | 2048   | soft | N/A   |
| 1536x1536                     | 1536  | 1536   | soft | N/A   |
| large                         | 1024  | 1024   | soft | N/A   |
| medium_large                  | 768   | 0      | soft | N/A   |
| shop_single                   | 416   | 0      | soft | N/A   |
| woocommerce_single            | 416   | 0      | soft | N/A   |
| shop_catalog                  | 324   | 0      | soft | N/A   |
| woocommerce_thumbnail         | 324   | 0      | soft | N/A   |
| medium                        | 300   | 300    | soft | N/A   |
| thumbnail                     | 150   | 150    | hard | 1:1   |
| woocommerce_gallery_thumbnail | 100   | 100    | hard | 1:1   |
| shop_thumbnail                | 100   | 100    | hard | 1:1   |
| shop_thumbnail                | 0     | 0      | soft | N/A   |
| shop_catalog                  | 0     | 0      | soft | N/A   |
| woocommerce_gallery_thumbnail | 0     | 0      | soft | N/A   |
| woocommerce_single            | 0     | 0      | soft | N/A   |
| woocommerce_thumbnail         | 0     | 0      | soft | N/A   |
| 2048x2048                     | 0     | 0      | soft | N/A   |
| 1536x1536                     | 0     | 0      | soft | N/A   |
| shop_single                   | 0     | 0      | soft | N/A   |


`$ sudo -u www-data wp wp media import "/home/huckfinn/uploads/2021/IMG_20210329_134301.jpg" --user="robertsmoto" --path="/var/www/html" --title="title" --alt="alt" --desc="description" --porcelain`

`$ wp wc product update 78 --user="robertsmoto" --path="/var/www/html" --images='[{"id":"111"},{"id":"112"},{"id":"113"}]'`