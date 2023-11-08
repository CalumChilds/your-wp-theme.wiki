Now that you've built your own WordPress theme, we're going to turn that into a full-blown e-commerce store! 

WooCommerce is mostly used for selling physical products, but you can also use it to sell digital products (such as website templates, images and e-books).

## Installing WooCommerce
To install a new plugin, hover over the Plugins button on the left, then click "Add New", as shown below:

![image](https://user-images.githubusercontent.com/25369857/217007326-4dfba0c8-ab65-436e-a7b4-acbf272df1f2.png)

![image](https://user-images.githubusercontent.com/25369857/217007728-841fddba-6c14-423e-ac13-c0eff4a35947.png)

![image](https://user-images.githubusercontent.com/25369857/217008281-89b09caa-50e6-4952-9526-eb2ad0de7401.png)

(The Installation process may take a few minutes.) Once it's installed, click the blue "Activate" button.

*Extra info: Until you "Activate" a plugin, it's code isn't run on the website and you can't access any of it's functionality. You can always deactivate a plugin at any time, although beware that you will loose the plugin's functionality until you activate it again.*

When you've activated WooCommerce, you should see a screen like this:

![image](https://user-images.githubusercontent.com/25369857/217009675-9aa4afc6-4249-4b69-b397-fd13530addb0.png)

Because this is a demonstration website we're creating, you don't need to enter your actual address (but you can if you want.) You can always enter a fake address like this (but keep the email address the same as it already is:)

![image](https://user-images.githubusercontent.com/25369857/217009979-6f020f86-54f7-4949-b091-0d933d5810c4.png)

You'll then see a pop-up that asks you if you want to share usage data with the WooCommerce developers. You can click either option - it won't affect the WooCommerce functionality.

For the third step, you'll see a screen like this. There are multiple product types that you can sell with WooCommerce (most of them require you to pay for extra software), but since this is a tutorial, select the "Physical products" and "Downloads" options.

![image](https://user-images.githubusercontent.com/25369857/217012388-8b3492ce-b475-416d-935d-e694e6c4d505.png)

When you see a screen like the one shown below, click the **Free Features** tab.

![image](https://user-images.githubusercontent.com/25369857/217013387-c481db14-223e-4e5a-8af7-5699598d1f71.png)

WooCommerce wants to install some extra plugins that it thinks will make your website easier-to-use. Because we're building a demo site, we probably won't use most of these plugins (although you probably will if you decide to build your own online store!)

Click the down arrow (circled in red below:) 

![image](https://user-images.githubusercontent.com/25369857/217014086-58ffb338-84f4-4e4d-b364-ff1e41205c19.png)

Then click the arrow circled in red then the one circled in blue:

![image](https://user-images.githubusercontent.com/25369857/217014830-14674eda-0f8f-40a6-87ef-7d7e2e1bea5a.png)

Then scroll to the bottom and click "Continue".
When you're on the next screen, click the blue "Continue with my active theme" button.

![image](https://user-images.githubusercontent.com/25369857/217015268-b0db00f5-8557-4be4-b83d-e7298eca2d4c.png)

And, that's it! You've now completed the setup process for your WooCommerce store. The next step is to add support in our theme for it.
## Adding theme support

We're now going to let WooCommerce know that our theme supports it's functionality. To do this, add the below code to your `functions.php` file **after the `your_wp_theme_setup` method** (but before the `?>` at the bottom of the file):

```
function your_wp_theme_woocommerce_support() {
	add_theme_support('woocommerce');
}
add_action('after_setup_theme','your_wp_theme_woocommerce_support');
```
## Creating products
Next up, we're going to create some products for our online store. To do this, on the left, go to Products > Add New. You should see a screen like this:
![image](https://user-images.githubusercontent.com/25369857/217451786-462a51c1-3f50-4df8-835c-961b688380ec.png)

Fill in the product title and description fields, since we'll be looking at the different ways on how you can customise a product listing. You can also upload image(s) of your product if you want.

If you want to customise your product further, scroll down to the bottom of the page and have a look at the customisation options that are available to you. If you set up a real e-commerce website, you will probably make use of these options.
## Setting up payment options
You won't need to do this for your demo website, but on a real e-Commerce store, you'll need to set up your payment options so customers can pay you when buying your products.

Most online shops use Stripe or PayPal to process their payments, but other payment providers can also be used with WooCommerce, such as their own solution, WooCommerce Payments. It's a good idea to see what fees they charge on each transaction and which one has the features you want before committing to one.

To use a payment solution that isn't WooCommerce Payments (which we installed earlier when setting up the website), go to Plugins > Add New then search for "woocommerce" and the name of the payment solution (Stripe, PayPal, etc.)
## Adding the cart button
We'll also need to add a cart button in our navigation bar so the user can check the items they have in their cart. To do this, click the Customize button then Menus > My Menu.

Once you're there, click the "Add Items" button. Then click the "Cart" option. If you can't see it, you may need to scroll down.

After that, click the blue "Publish" button. Now you have your own e-Commerce store!
## Extension 1: Create a digital product
Not only can you sell physical products on your store, you can also sell digital downloadable products too!

*(Hint: the options that allow you to make your products both digital and downloadable are on the "Add New Product" screen we were on earlier.)*
## Extension 2: Add to (or replace) default WooCommerce styling
As you browse around your new e-Commerce website, you'll probably see that the WooCommerce imposes a lot of it's own styles on your website. A lot of them are structural (such as columns) but there are some you probably want to change, such as the colour of the buttons.

You'll need to find the class names for each of the WooCommerce elements you want to change the styling of. (For example, if you wanted to change how the Add to Cart button looks, you'd need to find the class names that button has. (In this case, it's `single_add_to_cart_button`.)