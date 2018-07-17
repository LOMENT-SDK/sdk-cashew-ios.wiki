## Login & Registration

Once the new account has been created the next step is to login to the Cashew server. This is accomplished by using the CNMUserServices class:

```objc
[CNMUserServices
	authenticateUser:self.usernameTextField.text
        andPassword:self.passwordTextField.text
	withCompletion:^(CNMUser*user,NSError*error)
        {
	   dispatch_async(dispatch_get_main_queue(),^ 
	   {
		if(!error)
		{
			//Handle success
		}
		else
		{
		}
	   }); 
        }];
```

At this point we need to understand a tiny bit about the Loment Cashew architecture. The Cashew architecture allows a single user to have multiple independent accounts. In this way a single user can have a work account, a friends account, a family account, etc. But to use the system a user must have at least one account. Here we are creating a single account for this user. This only needs to be called once, not everytime we login. But it does need to be called after we login because we need to know what user to add the account to:

```objc
[CNMUserServices 
	addCashewUsername:name 
	forUser:self.user 
	withCompletion:^(CNMUser *user, NSError *error)
        {
	  dispatch_async(dispatch_get_main_queue(), ^{ 
		if (!error)
		{
		} else {
			// Handle Failure
		} 
	 });
       }];
```

## Change Password

If we want to change the password, then we need to enter Current password and New password. In ChangePasswordVC class:

```objc
[CNMUserServices changepasswordForEmail:userName withCurrentPassword:oldPwd.text andNewPassword:nPwd.text withCompletion:^(CNMUser *user, NSError *error) {
if(!error)
{
//Show success alert 
} else
{
//Handle Failure
}
}];
```

## Forgot Password

If we have forgotten the password, then using Forgot password where we have to pass Email ID.

```objc
[CNMUserServices recoverPasswordForEmail:self.emailTextField.text withCompletion:^(CNMUser *user, NSError *error)
{
dispatch_async(dispatch_get_main_queue(), ^{
if (!error) {
//Show success alert
} else {
//Handle failure
}
});
}];

