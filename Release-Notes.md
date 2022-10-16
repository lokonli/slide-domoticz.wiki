### Version 1.0.1 (16-10-2022)

* Fixed compatibility with new Domoticz version (>14760, October 2022)
* For newer Domoticz versions (>14760, October 2022) blinds will be created with 'stop' button included.

### 0.1.6 (15-12-2019)

I've modified the open/close boundaries a bit, because I noticed the position of the curtains not always go to 0% or 100% when opening/closing.

* If the position < 13% then the position in Domoticz will be reported as 0% (is open)
* If the position > 87% then the position in Domoticz will be reported as 100% (is closed)

### 2-12-2019
Small update to improve support of multiple slides.
If you remove a slide device in Domoticz it will be recreated automatically.

As far as I know all bugs are solved now. I'm waiting for some more test results, then I'll publish the plugin.

### 0.0.1 (1-12-2019)
This is an alpha release.

The plugin is only tested with one slide. Coming week I'll install my second slide, and test whether multiple slides work as well.

