# Nykant

Webshop for Nykant ApS, built in C# / .NET.

- `NykantMVC`: the shop itself (ASP.NET Core MVC): products, bag, checkout, orders, invoices, coupons and reviews.
- `NykantAPI`: separate ASP.NET Core API with Entity Framework Core.
- `NykantIS`: identity server built on IdentityServer4.
- `MySqlMigrations` / `SqlServerMigrations`: database migrations per provider.

## Configuration

No secrets are stored in the repository. Set them with `dotnet user-secrets` or environment variables
(use `__` as separator, for example `MailSettings__Password`):

- `ConnectionStrings:*`
- `StripeSKKey`, `StripePKKey`
- `ClientClientSecret`, `MVCClientSecret` (same values in `NykantMVC` and `NykantIS`)
- `MailSettings:Username`, `MailSettings:Password`
- `Google:ClientId`, `Google:ClientSecret`
- `Seed:AdminPassword`, `Seed:TesterPassword` (used the first time `NykantIS` creates its users)
