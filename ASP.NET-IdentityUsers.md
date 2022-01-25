# Extending ASP.NET IdentityUsers

I’ve used the default ASP.NET IdentityModels to initialise a Code-First schema on a local database server. Anyone running the application after that could register an email address and password combination, login using that and manage his/her account. What if we wanted to extend this to include a user name, or some other field? Well, first the extra field, in this case ‘Name’, must be added to the ApplicationUser class in *IdentityModels.cs*:

```
public class ApplicationUser:IdentityUser
{
	[StringLength(160)]
	public string Name { get; set; }

	public async Task<ClaimsIdentity> GenerateUserIdentityAsync(UserManager)<ApplicationUser>manager)
	{
		var userIdentity = await manager.CreateIdentityAsync(this, DefaultAuthenticationTypes.ApplicationCookie);
		return userIdentity;
	}
}
```

To this property I’ve added the ‘*StringLength()*‘ attribute, since I want to limit the user name to 160 characters – this limit is applied to the database column when the migration is run.

If you want to list users in the application view, the names can be referenced using something like ‘*@item.CalendarUser.Name*‘.

Users will need to add their (user)names on the Register page, in addition to their email addresses and passwords. To enable this, we can add the ‘_Name_‘ property to *AccountViewModel.cs*, under the *RegisterViewModel* class:

```
public class RegisterViewModel
{
	[Required]
	[StringLength(160)]
	[Display(Name="Name"]
	public string Name { get; set; }
	...
}
```

Modifying the code in */Views/Account/Register.cshtml* is a simple matter of copying and pasting one of the form elements and renaming it. The Register action in *AccountController.cs* also needs to be modified, so the Register page will post back the user’s registered name:

```
public async Task<ActionResult> Register(RegisterViewModel model)
{
	if (ModelState.IsValid)
	{
		var user = new ApplicationUser
		{
			UserName = model.Email,
			Email = model.Email,
			Name = model.Name
		}
		var result = await UserManager.CreateAsync(user, model.Password);
		if (result.Succeeded)
		{
			await SignInManager.SignInAsync(user, isPersistent:false, rememberBrowser.false);
			return RedirectToAction("Index", "Home");
		}
		AddErrors(result);
	}
}
```

All I’ve really done to the default method is add ‘*Name = model.Name*‘ to the instance of *ApplicationUser*.

In the Package Manager Console, add this change as a migration script, and update the database. You might want to populate the ‘Name’ field in the table in the Server Explorer manually.

#DotNet #Identity #Security #Authentication