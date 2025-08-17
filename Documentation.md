# Overview
All methods and properties provided by this plugin are accessible under the `ItchAuth` autoload that will be added when the plugin is enabled.

# User operations
## Login user
You can use the `login_user(client_id)` method to prompt the user to login with their Itch.io account. The `client_id` must be a string containing the Client ID of your Itch.io OAuth application (more info [here](https://github.com/Elip100/godot-itch-oauth/wiki/OAuth-App-Requirements)). Once the user has completed the login process, the `user_logged_in` signal will be emitted and you can access the user's ItchUser object with `ItchAuth.current_user`. If the login process fails for any reason other than the user clicking the cancel button, `login_failed` will be emitted and `current_user` will remain `null`.

## Logout user
Using the `logout_user()` method will reset the `current_user` property to `null` and allow you to login another user.

## `ItchUser` object
The logged in user's properties are stored in an `ItchUser` resource. The resource has the following properties:
* `username`: String
* `gamer`: Bool
* `display_name`: String
* `cover_url`: String
* `user_url`: String
* `press_user`: Bool
* `developer`: Bool
* `id`: Int
* `access_token`: String (not exported)

These are the same properties that are returned by [the API](https://itch.io/docs/api/serverside#reference/profileme-httpsitchioapi1keyme), with `url` renamed to `user_url`. You can update the properties of an `ItchUser` object by calling `ItchAuth.update_user_data(user: ItchUser)`.

# Customizing the popup
When logging in the user, they are presented with an access token that they must copy and paste into a popup in the Godot project. By default, this popup uses the default Godot UI theme with the exception of a few tweaks. To customize the popup's theme, simply edit the scene at `res://addons/itch-oauth/OAuth Manager/oauth_popup.tscn`. You can edit the theme of the UI components, as well as the popup animation that is found in the `AnimationPlayer` node. This animation plays when the popup is shown and plays in reverse when it is closed. You can edit almost anything in this scene other than node names and the plugin will work properly.