# Overview
All methods and properties provided by this plugin are accessible under the `ItchAuth` autoload that will be added when the plugin is enabled.
# Instructions
## Login user
You can use the `login_user(client_id)` method to prompt the user to login with their Itch.io account. The `client_id` must be a string containing the Client ID of your Itch.io OAuth application. Once the user has completed the login process, the `user_logged_in` signal will be emitted and you can access the user's ItchUser object with `ItchAuth.current_user`.
## Logout user
Using the `logout_user()` method will reset the `current_user` property to `null` and allow you to login another user.