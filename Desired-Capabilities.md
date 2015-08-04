| Capability | Description | Desktop | Store App<br/>(Modern) | Value(s) |
| ---------- | ----------- | ------- | --------- | ----- | -------- |
| `platformName` | Platform of the application under test (AUT). | Y | Y | `Windows` (default), `WindowsModern` or `WindowsPhone` (not supported yet). Where: <br/><br/> `Windows` denotes traditional [desktop applications](Desktop-Applications.md), `WindowsModern` denotes [universal apps](Universal-Apps.app) (formerly known as store apps, modern UI apps, or Metro-style apps), and `WindowsPhone` denotes [Windows Phone apps](Windows-Phone-Apps.md). |
| `appId` | An identifier for the desktop AUT | Y | N | Defaults to `Windows`. |
| `app` | An URL to the installation package. | Y | Y | |
| `appChecksum` | | Y | Y | |
| `packageName` | The package name of a store app. | N | Y | |
| `checkInstalledCommand` | | Y | N | |
| `installCommand` | | Y | N | |
| `uninstallCommand` | | Y | N | |
| `backupCommand` | | Y | N | |
| `restoreCommand` | | Y | N | |
| `openCommand` | | Y | N | |
| `closeCommand` | | Y | N | |
| `keyboardDelay` | A delay (in milliseconds) between keystrokes. | Y | Y | Defaults to 50 ms. |
| `overlayHighlightDelay` | The amount of time (in milliseconds) for highlighting elements that match the search criteria. | Y | Y | Defaults to 500 ms. |
| `overlayTargetDelay` | The amount of time (in milliseconds) for pointing out the target of a mouse movement. | Y | Y | Defaults to 50 ms. |
| `changeBuildStrategy` | | Y | Y | `reinstall` (default), `upgrade` |
| `resetStrategy` | | Y | Y | `fastReset` (default), `fullReset`, `noReset` |

