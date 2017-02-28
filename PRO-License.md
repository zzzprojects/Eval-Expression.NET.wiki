## Free VS Pro
Every month, a new monthly trial of the PRO Version is available to let you evaluate all its features without limitations.

| Features | FREE Version | [PRO Version](http://eval-expression.net/#pro) |
| ------------ | :-------------: | :-------------: |
| Maximum Characters | 50 | Unlimited |
| Commercial License | No | Yes |
| Royalty-Free | No | Yes |
| Support & Upgrades (1 year) | No | Yes |

Learn more about the **[PRO Version](http://eval-expression.net/#pro)**

## Setup License from config file
The license name and key can be directly be added in the app.config or web.config file in the appSettings section.

```csharp
<appSettings>
	<add key="Z_Expressions_Eval_LicenseName" value="[licenseName]"/>
	<add key="Z_Expressions_Eval_LicenseKey" value="[licenseKey]"/>
</appSettings>
```

> ENSURE to always test the license the first time you setup it

> Require >= v1.0.32

## Setup License from code
Upon purchase completion, an email will be sent with your license key information.
```csharp
// using Z.Expressions; // Don't forget to include this.

string licenseName = //... PRO license name
string licenseKey = //... PRO license key

EvalManager.AddLicense(licenseName, licenseKey);
```

## Recommendation
- Use the config file to store your license name and license key.
- **Web App:** Use Application_Start in global.asax to activate your license.
- **WinForm App:** Use the main thread method to activate your license.
- **Win Service:** Use the OnStart method to activate your license

> The AddLicense must always be set before the first call to the library. Otherwise, the monthly trial will start.

## How can I check if my license is valid?
The validate method allow you to know whether your license is valid or not.
```csharp
string licenseErrorMessage;
if (!Z.Expressions.EvalManager.ValidateLicense.ValidateLicense(out licenseErrorMessage))
{
    throw new Exception(licenseErrorMessage);
}
```