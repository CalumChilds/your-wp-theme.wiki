Hello and welcome to the Building a WordPress Theme tutorial! You'll learn how to build a basic WordPress theme from scratch to use on your own blog or website. Let's jump right in!

## Installation of local environment
We'll be using [Local](https://localwp.com/) to create a local WordPress environment. This means you'll be able to run WordPress without having to worry about web servers or hosting fees!

## The basics of WordPress themes
WordPress is built using PHP and mySQL, but in recent years it has used React to make the new Gutenberg editor.

To make a WordPress theme, you *must* have two files: `index.php` and `style.css`. For this tutorial, we'll be creating and using the following files:

## CSS
At the top of the theme's `style.css` file, you'll see a comment that looks like this:
```
/*
Theme Name: Your WordPress Theme
Theme URI: http://yourwebsite.com/
Author: Calum Childs
Author URI: http://yourwebsite.com/
Description: This is your WordPress theme.
Version: 1.0.0
License: GNU General Public License v2 or later
License URI: LICENSE
Text Domain: your-wp-theme
*/
``` 
The above CSS comment has to appear at the top of the theme's `style.css` file. It tells WordPress information about the theme and the people that made it. Feel free to change any of the default information. 

*Note: If you change the text domain, make sure to replace **your-wp-theme** with your own text domain in this tutorial.*

## Displaying the content
First, we need to tell WordPress how we want to display content on the following page types:
* blog posts
* static pages
* home page
* search results

So let's get started!

### The Loop
If you're creating a blog, you'll want all your blog posts to be displayed on the front page of the website. The code that displays each blog post is called **The Loop**. Below is an example of a list of blog posts being displayed:

![image](https://user-images.githubusercontent.com/25369857/213238871-e4f6e8c4-cb5a-471b-8f68-a68b2107c723.png)

To do this, go to `index.php` and after the `get_header();` function, create an if statement 

### Posts and Pages
Blah.
### Home Page
## Adding the styling

## Customisation
This theme is designed so you can change the colours and fonts it uses easily just by changing a few lines of the CSS code.

## Extension 1: Add a sidebar
## Extension 2: Create a static front page
## Extension 3: Install some plugins

*Note: When you're creating your own WordPress websites, only install and activate plugins that are absolutely necessary. The more plugins you have, the slower your website will be and the more security vulnerabilities there could be in your website.*
## Extension 4: Try to make your WordPress theme release-ready
Most WordPress themes that are used on websites are on the [WordPress Theme Directory](https://wordpress.org/themes). Using the [WordPress Theme Developers Handbook](https://developer.wordpress.org/themes/releasing-your-theme/) and other resources, try to make your theme ready to be released into the WordPress Theme Directory.