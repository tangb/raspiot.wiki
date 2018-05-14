Module content is described on `desc.json` on root of module directory.

# Content #
This desc.json follows this syntax:
* icon (string): an icon string from [material design icons](https://materialdesignicons.com/)
* system: this section holds files to load during system startup
  * services (array): list of services files to load. Usually module service is used both on config and widget.
  * widgets
    * html (array): list of widget html files (widget template, dialogs...)
    * js (array): list of widget js files (widget directive...)
* config
  * js (array): list of configuration js files (config directive...)
  * html (array): list of configuration html files (config directive template, config dialogs...)
  * css (array): list of custom css files used on templates

All of those parameters are not required but it is recommended to provide at least an icon (a default one is attributed if it is not specified).

## Sample ##
Sample of system module:
```
{
    "icon": "heart-pulse",
    "system": {
        "widgets": {
            "js": ["widgets/clock.widget.js", "widgets/monitor.widget.js"],
            "html": ["widgets/clock.widget.html", "widgets/monitor.widget.html", "widgets/monitorDialog.widget.html"]
        },  
        "services": ["system.service.js"]
    },  
    "config": {
        "js": ["system.directive.js"],
        "html": ["system.directive.html"]
    }   
}
```

# Path #
Paths are automatically handled and fixed by application. So in your `desc.json` you must refer to a path relative to your module root.

To explain it with real example, please take a look on sample file above. It refers to this following module tree:
```
<system module root>
 ├─ widgets
   ├─ clock.widget.html
   ├─ clock.widget.js
   ├─ monitorDialog.widget.html
   ├─ monitor.widget.html
   ├─ monitor.widget.js
 ├─ desc.json
 ├─ system.directive.html
 ├─ system.directive.js
 ├─ system.service.js
```

# What is it used for ? #
During front application startup, raspiot configuration is loaded. With this configuration, installed modules are deducted and `desc.json` files are automatically downloaded.

Once the description file downloaded, mandatory modules stuff is injected in angular application using ocLazyLoad library (services and widget directives) and templates are cached (using angular templateCache). The use of templateCache does all the magic about short module templates paths.

Finally, the application can be displayed. This way of doing decreases startup time loading only useful files and it allows to install/uninstall modules easily.

Last thing to say is module configuration files are only loaded when user opens module config page in settings area.

