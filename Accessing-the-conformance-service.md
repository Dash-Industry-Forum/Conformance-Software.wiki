There are three ways to access our conformance service.

1. via the graphical user interface in [http://dashif.org/conformance.html](http://dashif.org/conformance.html).

The user can provide a local test MPD by uploading, or offer an URL to the MPD file, then click "submit". Another approach is passing the URL by appending an argument to the link, eg. `?mpdurl=http://dash.edgesuite.net/dash264/TestCases/1a/qualcomm/1/MultiRate.mpd`

2. via the command line tool. 

It's very convenient with wget or curl. The format is:

`wget --post-data 'urlcode=["MPDlocation","mpdvalidator",0]' -q ProcessLocation -O Output`

`curl -d 'urlcode=["MPDlocation","mpdvalidator",0]' ProcessLocation`

Here `MPDlocation` is the URL of the test MPD file. `ProcessLocation` is where the process.php is located. `Output` is the file name where you want to save the conformance result. If you want to display it directly in the console, then simply replace it with `-`. Curl output the result to display by default. 

An example is: `wget --post-data 'urlcode=["http://dash.edgesuite.net/dash264/TestCases/1a/qualcomm/1/MultiRate.mpd","mpdvalidator",0]' -q http://xxx/Conformance-Software/webfe/process.php -O -`

3. via a simple test page. 

This test page redirects to the result folder when the conformance is finished (please make sure to allow the pop-ups from the test page). The URL is `http://xxx/Conformance-Software/webfe/SimpleTest.html`.
Currently the test MPD cannot be changed. 