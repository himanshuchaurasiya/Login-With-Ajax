# Login-With-Ajax
A custom WordPress plugin that enables secure AJAX-based user login without page reload.
Built to improve user experience and demonstrate frontend-backend integration using WordPress AJAX hooks.

🚀 Features

AJAX-based login (no page refresh)

Secure authentication using WordPress core functions

Uses wp_ajax and wp_ajax_nopriv hooks

Nonce verification for security

Custom login form

Error & success message handling

Lightweight and optimized

🛠️ Technologies Used

PHP

WordPress Plugin API

WordPress AJAX (admin-ajax.php)

jQuery

HTML/CSS

WordPress Authentication Functions (wp_signon, wp_verify_nonce)

📦 Installation

Download or clone this repository.

Upload the plugin folder to /wp-content/plugins/

Activate the plugin from WordPress Admin → Plugins

Add the login form where required (shortcode/template integration if implemented).

⚙️ How It Works

User submits login form.

jQuery sends AJAX request to admin-ajax.php.

WordPress handles request via wp_ajax_nopriv_ hook.

Credentials are validated using wp_signon().

JSON response is returned.

UI updates without page reload.

📌 Purpose of This Project

This plugin was developed to:

Practice WordPress AJAX implementation

Understand secure authentication flow

Improve frontend + backend integration skills

Build custom login solutions without heavy third-party plugins
