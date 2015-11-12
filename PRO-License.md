## Free VS Pro
Features | FREE Version | [PRO Version](http://eval-expression.net/#pro)
------------ | :-------------: | :-------------:
Maximum Characters | 50 | Unlimited
Commercial License | No | Yes
Royalty-Free | No | Yes
Support & Upgrades (1 year) | No | Yes
Learn more about the [PRO Version](http://eval-expression.net/#pro)

## Setup License
```csharp
string licenseName = //... PRO license name
string licenseKey = //... PRO license key

EvalManager.AddLicense(licenseName, licenseKey);
```

## Recommandation
The PRO License must be activated before the first use of the library:
- Web Application: Activate the license in global.asax (Application_Start)
- WinForm Application: Activate the license in the main thread method

> We recommend to set the License name and license key value in the config file
