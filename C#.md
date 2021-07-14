* ClickOnce Versionsnummer im Programm (funktioniert nur wenn das Programm installiert ist (nicht in der IDE))
```c#
Version myVersion;
if (ApplicationDeployment.IsNetworkDeployed)
{
    myVersion = ApplicationDeployment.CurrentDeployment.CurrentVersion;
    this.Text += string.Format(CultureInfo.InvariantCulture, @"(Version {0})", myVersion);
}
```