Now that you've built your own WordPress theme, we're going to turn that into a full-blown e-commerce store! 

WooCommerce is mostly used for selling physical products, but you can also use it to sell digital products (such as website templates, images and e-books).

## Installing WooCommerce
To install a new plugin, hover over the Plugins button on the left, then click "Add New", as shown below:

![image](https://user-images.githubusercontent.com/25369857/217007326-4dfba0c8-ab65-436e-a7b4-acbf272df1f2.png)

![image](https://user-images.githubusercontent.com/25369857/217007728-841fddba-6c14-423e-ac13-c0eff4a35947.png)

![image](https://user-images.githubusercontent.com/25369857/217008281-89b09caa-50e6-4952-9526-eb2ad0de7401.png)

(The Installation process may take a few minutes.) Once it's installed, click the blue "Activate" button.

*Extra info: Until you "Activate" a plugin, it's code isn't run on the website and you can't access any of it's functionality. You can always deactivate a plugin at any time, although beware that you will loose the plugin's functionality until you activate it again.*

## Adding theme support

Whilst this step isn't required, it's a good idea to declare that your theme supports WooCommerce. Add this code to your `functions.php` file:

```

```
We'll also need to add a cart button in our navigation bar so the user can check the items they have in their cart. To do this, go to `header.php` and enter the following code after [**enter point where dynamically-created nav bar ends here**]:

```

```
## Creating products
Next up, we're going to create some products for our online store. To do this, go to Products > Add New. You should see a screen like this:
[get image of WooCommerce add new product screen here]

Fill in the product title and description fields, since we'll be looking at the different ways on how you can customise a product listing. To do this, scroll down to the bottom of the page 
## Setting up payment options

## Adding the basket button

## Extension 1: Add to (or replace) default WooCommerce styling

## Extension 2: Create a digital product
