(Python)
```python
from selenium.webdriver import Remote, DesiredCapabilities

desired_caps = {
    'platformName': 'WindowsModern',
    'app': 'http://your-ci-server/path/to/your/pacakge.zip',
    'packageName': 'your-app-package-name',
}

driver = Remote('http://your-winappdriver-server:4444/wd/hub', desired_caps)
```
