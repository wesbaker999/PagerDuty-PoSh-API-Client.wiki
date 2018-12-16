# Installation Steps
> Note this is not a guide - do not follow this procedure.  This was my experience installing on my own dev machine, and is intended to help others get around similar issues as I experienced.

1. Fork and Clone the Project locally
2. Install the Module - Copy to C:\Windows\System32\WindowsPowerShell\v1.0\Modules\PagerDuty so it's available for all users, then Run PS command "Import-Module PagerDuty"
3. At this point I tried Get-PagerDutyIncident, but got Error message:
```
Exception calling "ApiGet" with "1" argument(s): "Exception calling "ApiCallBase" with "5"
argument(s): "The underlying connection was closed: Could not establish trust relationship
for the SSL/TLS secure channel.""
At C:\WINDOWS\system32\WindowsPowerShell\v1.0\Modules\PagerDuty\Incidents\Incidents.ps1:93
char:13
+             $Result = $PagerDutyCore.ApiGet($Uri)
+             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (:) [], MethodInvocationException
    + FullyQualifiedErrorId : ScriptMethodRuntimeException

You cannot call a method on a null-valued expression.
At C:\WINDOWS\system32\WindowsPowerShell\v1.0\Modules\PagerDuty\Incidents\Incidents.ps1:94
char:13
+             $Result.pstypenames.Insert(0,'PagerDuty.Incident')
+             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (:) [], RuntimeException
    + FullyQualifiedErrorId : InvokeMethodOnNull
```

This presented as an SSL issue, but was caused by the module trying to connect to an invalid site.  During my first run, I was prompted for Domain, but I entered mydomain.pagerduty.com, instead of just mydomain.  Subsequently to that, a check in the PagerDutyCore.psm to address this potential error was failing:

```
if ($this.domain -contains ".pagerduty.com") {
            $this.domain = $this.domain.Replace(".pagerduty.com","")
        }
```

# Installation Steps
1. Fork and Clone the Project locally
2. Install the Module - Copy to C:\Windows\System32\WindowsPowerShell\v1.0\Modules\PagerDuty so it's available for all users, then Run PS command "Import-Module PagerDuty"
3. At this point I tried Get-PagerDutyIncident, but got Error message:
```
Exception calling "ApiGet" with "1" argument(s): "Exception calling "ApiCallBase" with "5"
argument(s): "The underlying connection was closed: Could not establish trust relationship
for the SSL/TLS secure channel.""
At C:\WINDOWS\system32\WindowsPowerShell\v1.0\Modules\PagerDuty\Incidents\Incidents.ps1:93
char:13
+             $Result = $PagerDutyCore.ApiGet($Uri)
+             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (:) [], MethodInvocationException
    + FullyQualifiedErrorId : ScriptMethodRuntimeException

You cannot call a method on a null-valued expression.
At C:\WINDOWS\system32\WindowsPowerShell\v1.0\Modules\PagerDuty\Incidents\Incidents.ps1:94
char:13
+             $Result.pstypenames.Insert(0,'PagerDuty.Incident')
+             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (:) [], RuntimeException
    + FullyQualifiedErrorId : InvokeMethodOnNull
```

This presented as an SSL issue, but was caused by the module trying to connect to an invalid site.  During my first run, I was prompted for Domain, but I entered mydomain.pagerduty.com, instead of just mydomain.  Subsequently to that, a check in the PagerDutyCore.psm to address this potential error was failing:

```
if ($this.domain -contains ".pagerduty.com") {
            $this.domain = $this.domain.Replace(".pagerduty.com","")
        }
```

Looks like this was intended to use the -match operator instead of contains. I updated my code to replace -contains with -match and then deleted the authSetting.json file from my ..\Documents\WindowsPowershell\Modules\PagerDuty folder to force it to prompt again and assign correct values.

4. Try Get-PagerDutyIncident - this now worked without error.
