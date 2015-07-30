This gem provides a `Metova::Identity` model for managing multiple authentication providers. It also provides three controllers to help with OAuth.

#### `Metova::Api::SessionsController`

This controller accepts an `access_token` and (optionally) `token_secret`, then uses them to request the UID from the `provider` parameter. It creates a user if one does not exist with the UID/provider, then returns the User JSON using `respond_with`. 

#### `Metova::RegistrationsController`

Overrides Devise' `build_resource` method to build a `Metova::Identity` if information is present in the session. This is needed whenever the callback controller doesn't get enough information to make a valid user (for ex: Twitter not providing email) and needs to request more information from the user.

Use the helper method `has_omniauth_session_data?` in the view to hide/show fields on the new.html template. For example, you may want to hide password fields if the OmniAuth session exists, since an OmniAuth login does not require one.

#### `Metova::OmniauthCallbacksController`

Handles the four OAuth situations:

1. User is already logged in and signs in with a provider/UID combination => create a new identity and attach it to the user
2. User is already logged in but is already linked with the provider/UID combination => display a message that the combo is already taken
3. User is logged out and logs in with an existing provider/UID combination => find the identity that has that provider/UID and login that identity's user
4. User is logged out and logs in with a new provider/UID combination => create new identity and user, then log the user in

Override `after_invalid_user_sign_up_path` to change the path when a user cannot be created from the OAuth data alone. Defaults to the new user path.

Override `after_successful_omniauth_path` to change the path when a user links an identity to their existing account. Defaults to the root path.