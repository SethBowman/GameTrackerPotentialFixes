# 🚧 Fixing "Sign Up With Email" in ASP.NET Core Identity

If signing up with email fails, it is usually because **email confirmation is required** but no email sender is configured. Below are three ways to fix it.

---

## Option 1: Disable Email Confirmation (Fastest for Development)

In `Program.cs`, disable the requirement so users can sign in immediately after registration:

```csharp
builder.Services
    .AddDefaultIdentity<ApplicationUser>(options =>
    {
        options.SignIn.RequireConfirmedAccount = false; // Disable for dev
        options.User.RequireUniqueEmail = true;         // Still enforce unique emails
    })
    .AddEntityFrameworkStores<ApplicationDbContext>();
````

---

## Option 2: Add a Development Email Sender (Recommended for Dev/Test)

Keep confirmation enabled, but log the emails instead of sending them.

Create `Services/DevEmailSender.cs`:

```csharp
using Microsoft.AspNetCore.Identity.UI.Services;
using Microsoft.Extensions.Logging;
using System.Threading.Tasks;

public class DevEmailSender : IEmailSender
{
    private readonly ILogger<DevEmailSender> _logger;
    public DevEmailSender(ILogger<DevEmailSender> logger) => _logger = logger;

    public Task SendEmailAsync(string email, string subject, string htmlMessage)
    {
        _logger.LogInformation("DEV EMAIL to {Email}\nSubject: {Subject}\nBody:\n{Body}",
            email, subject, htmlMessage);
        return Task.CompletedTask;
    }
}
```

Register it in `Program.cs`:

```csharp
builder.Services.AddSingleton<IEmailSender, DevEmailSender>();

builder.Services
    .AddDefaultIdentity<ApplicationUser>(options =>
    {
        options.SignIn.RequireConfirmedAccount = true;  // Keep confirmation
        options.User.RequireUniqueEmail = true;
    })
    .AddEntityFrameworkStores<ApplicationDbContext>();
```

When registering, check your **console logs**. A confirmation link will be printed there. Copy it into your browser to confirm the account.

---

## Option 3: Configure a Real Email Service (Production-Ready)

When deploying, configure a real email sender such as SendGrid or SMTP.

Example (using SendGrid):

```csharp
builder.Services.AddTransient<IEmailSender, SendGridEmailSender>();
```

And in `appsettings.json`:

```json
"SendGrid": {
  "ApiKey": "YOUR_SENDGRID_KEY"
}
```

---

## Other Common Gotchas

1. **Duplicate Emails**

   * If `options.User.RequireUniqueEmail = true`, duplicates will block signup.
   * Use a new email or delete the old user row in the database.

2. **Missing Email Input**

   * Ensure the Register page includes:

     ```html
     <input asp-for="Input.Email" class="form-control" />
     <span asp-validation-for="Input.Email" class="text-danger"></span>
     ```
   * And the model has:

     ```csharp
     [Required, EmailAddress]
     public string Email { get; set; }
     ```

3. **Authentication Not Enabled**

   * In `Program.cs` make sure:

     ```csharp
     app.UseAuthentication();
     app.UseAuthorization();
     ```

```
