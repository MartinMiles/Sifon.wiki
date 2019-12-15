**Features**

- backup, clean, restore selected Sitecore 9.x instance out-of-the-box with nice GUI
- you can choose the above operations for webroot, xConnect, Identity Server sites and all together
- environment auto-detection: hostnames, bindings, installed Solr instances
- supports multiple instances on a host via creating and selecting profiles
- all the above can be done on remote VM via WinRM (WsMan) with remote profile
- supports plugins both written in PowerShell or compiled .NET libraries
- plugins are kept in hierarchical order and, in fact, are crowdsourced
- respects Windows services: marketing automation, xConnect search indexer, processing engine and of course IIS