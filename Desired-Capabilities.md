# Desired Capabilities

<a name="platformName" />
**`platformName`:**

 * Description: Platform of the application under test (AUT).
 * Support: Desktop (Y), Store App (Y)
 * Value: `Windows` (default), `WindowsModern` or `WindowsPhone` (not supported yet).

    * `Windows` - A [[desktop applications|Desktop-Applications]] or the [[whole desktop|Whole-Desktop]]
    * `WindowsModern` - [[Windows Store apps|Store-Apps]] (also known as Windows 8 apps, modern UI apps, or Metro-style apps)
    * `WindowsPhone` - [[Windows Phone apps|Phone-Apps]]

<a name="appId" />
**`appId`:**

 * Description: The identifier for the desktop AUT.

   Because desktop applications do not have the concept of package names, an identifier should be provided to [[manage states|State-Management]] of each application separately.

 * Support: Only relevant to desktop applications.
 * Value: Defaults to `Windows`.

<a name="app" />
**`app`:**

 * Description: The URL to the installation package.

   The downloaded installation package will be cached for further use.

 * Support: Desktop (Y), Store App (Y)
 * Value: For example, `http://your-build-server/path/to/your/installation-package`

<a name="appChecksum" />
**`appChecksum`:**

 * Description: A MD5 checksum used to verify the integrity of the installation package.

   This capability helps WinAppDriver to detect whether the [[build (installation package) has been changed|State-Management#change-build-strategy]], or whether the the cached installation package could be reused. 

 * Support: Desktop (Y), Store App (Y)
 * Value: For example, `aa37e87483fb380a77f19c20415bf387`

<a name="packageName" />
**`packageName`:**

 * Description: The package name of a store app.
 * Support: Desktop (N), Store App (Y)
 * Value: For example, `Microsoft.CoolWindowsStoreApp`. Refer to [[How to find the package name of an app?|Store-Apps#find-package-name]] for more details.

<a name="changeBuildStrategy" />
**`changeBuildStrategy`:**

 * Description: The [[strategy of changing builds|State-Management#change-build-strategy]].
 * Support: Desktop (Y), Store App (Y)
 * Value: `reinstall` (default) or `upgrade`.

<a name="resetStrategy" />
**`resetStrategy`:**

 * Description: The [[strategy of resetting application states|State-Management#reset-strategy]].
 * Support: Desktop (Y), Store App (Y)
 * Values: `fastReset` (default), `fullReset` or `noReset`.

<a name="keyboardDelay" />
**`keyboardDelay`:**

 * Description: A delay (in milliseconds) between keystrokes.
 * Support: Desktop (Y), Store App (Y)
 * Value: Defaults to 50 ms.

<a name="overlayHighlightDelay" />
**`overlayHighlightDelay`:**

 * Description: The amount of time (in milliseconds) for highlighting elements that match the search criteria.
 * Support: Desktop (Y), Store App (Y)
 * Value: Defaults to 500 ms.

<a name="overlayTargetDelay" />
**`overlayTargetDelay`:**

 * Description: The amount of time (in milliseconds) for pointing out the target of a mouse movement.
 * Support: Desktop (Y), Store App (Y)
 * Value: Defaults to 50 ms.

<a name="checkInstalledCommand" />
**`checkInstalledCommand`:**

 * Description: A custom command to check whether the application is already installed.
 * Support: Only relevant to desktop applications.
 * Value: Refer to [[custom actions|Desktop-Applications#custom-actions]] for more details.

<a name="installCommand" />
**`installCommand`:**

 * Description: A custom command to install the application.
 * Support: Only relevant to desktop applications.
 * Value: Refer to [[custom actions|Desktop-Applications#custom-actions]] for more details.

<a name="uninstallCommand" />
**`uninstallCommand`:**

 * Description: A custom command to uninstall the application.
 * Support: Only relevant to desktop applications.
 * Value: Refer to [[custom actions|Desktop-Applications#custom-actions]] for more details.

<a name="backupCommand" />
**`backupCommand`:**

 * Description: A custom command to backup application states.
 * Support: Only relevant to desktop applications.
 * Value: Refer to [[custom actions|Desktop-Applications#custom-actions]] for more details.

<a name="restoreCommand" />
**`restoreCommand`:**

 * Description: A custom command to restore application states.
 * Support: Only relevant to desktop applications.
 * Value: Refer to [[custom actions|Desktop-Applications#custom-actions]] for more details.

<a name="openCommand" />
**`openCommand`:**

 * Description: A custom command to open the application.
 * Support: Only relevant to desktop applications.
 * Value: Refer to [[custom actions|Desktop-Applications#custom-actions]] for more details.

<a name="closeCommand" />
**`closeCommand`:**

 * Description: A custom command to close the application.
 * Support: Only relevant to desktop applications.
 * Value: Refer to [[custom actions|Desktop-Applications#custom-actions]] for more details.

