There are three ways to access our conformance service.

* via the graphical user interface in [http://vm1.dashif.org/conformance/current/webfe/conformancetest.php](http://vm1.dashif.org/conformance/current/webfe/conformancetest.php).

You can provide a local test MPD by uploading, or offer an URL to the MPD file, then click "submit". Another approach is passing the URL by appending an argument `?mpdurl=MPDlocation` to the link. 

eg. [http://vm1.dashif.org/conformance/current/webfe/conformancetest.php?mpdurl=http://dash.edgesuite.net/dash264/TestCases/1a/qualcomm/1/MultiRate.mpd](http://vm1.dashif.org/conformance/current/webfe/conformancetest.php?mpdurl=http://dash.edgesuite.net/dash264/TestCases/1a/qualcomm/1/MultiRate.mpd)

* via the command line tool. 

It's very convenient with wget or curl. The format is:

`wget --post-data 'urlcode=["MPDlocation","mpdvalidator",0]' -q http://vm1.dashif.org/conformance/current/webfe/process.php -O Output`

`curl -d 'urlcode=["MPDlocation","mpdvalidator",0]' http://vm1.dashif.org/conformance/current/webfe/process.php`

Here `MPDlocation` is the URL of the test MPD file. `Output` is the file name where you want to save the conformance result. If you want to display it directly in the console, then simply replace it with -. Curl output the result to display by default. 

An example is: `wget --post-data 'urlcode=["http://dash.edgesuite.net/dash264/TestCases/1a/qualcomm/1/MultiRate.mpd","mpdvalidator",0]' -q http://vm1.dashif.org/conformance/current/webfe/process.php -O -`

* via a simple test page. 

This test page redirects to the result folder when the conformance is finished (please make sure to allow the pop-ups from the test page). The URL is [http://vm1.dashif.org/conformance/current/webfe/SimpleTest.html](http://vm1.dashif.org/conformance/current/webfe/SimpleTest.html).
Currently the test MPD cannot be changed. 