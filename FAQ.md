### How does work the plugin?
a) The user clicks on the Google button. The user is redirected on the Google page to allow authentication. 
b) The user allows your site to know about his/her email and his/her basic information.
c) Google redirect the user to the login page. In the redirection url there is a private token parameter.
d) The plugin use this private token to access the user information on the Google server, especially the user's email.
e) The plugin try to match the user's email with a Moodle account. If an account is matched, the user is logged in. If no account is matched, a new user is created.

### What if the user already have an existing account, with the same email, but (s)he usually use the common manual authentication?
The user will not be able to connect. Unhappily multiple authentication method is not currently supported by Moodle. It means it's possible to connect on the same Moodle account if Google and Facebook account have the same user's email, but it is not possible to connect on a same Moodle account with this plugin and the manual authentication method (normal login/password).

### What if the user already have an existing account but with a different email?
If Moodle allows user creation, then a new user will be automatically created. It can look bad, because user's can end up to have multiple account but if you check all internet sites, it is the standard. It is the user's role to know/remember what authentication method he used.

### What if the user don't remember the authentication method (s)he first picked?
The user needs to try all authentication until (s)he finds the relevant one.

### How can a user link an existing account to a provider?
Unhappily it is not supported currently. Personally I don't think it's going to impact many users.
