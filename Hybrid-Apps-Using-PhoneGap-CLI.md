<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;">
<div><b style="line-height: 1.5; background-color: transparent;">1. Open terminal (command line)</b></div>
<div>
<div><span style="line-height: 1.5; background-color: transparent;"><b><br>
</b></span></div>
<div><span style="line-height: 1.5; background-color: transparent;"><b>2. Create directory where you want and enter it</b></span></div>
</div>
</div>
<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;">
<div><i style="line-height: 1.5; background-color: transparent;">&nbsp; &nbsp;mkdir&nbsp;</i><i style="line-height: 1.5; background-color: transparent;">/path/to/project/folder</i><i style="line-height: 1.5; background-color: transparent;"><br>
&nbsp; &nbsp;cd /path/to/project/folder</i><i style="line-height: 1.5; background-color: transparent;">&nbsp;(for example)</i><i style="line-height: 1.5; background-color: transparent;"><br>
&nbsp; &nbsp;<font color="#ff0000">mkdir&nbsp;</font></i><font color="#ff0000"><i style="line-height: 1.5; background-color: transparent;">/var/www/html/workspaces-training/UCLA/workshop</i><i style="line-height: 1.5; background-color: transparent;">&nbsp;</i></font></div>
<div><i style="line-height: 1.5; background-color: transparent;"><font color="#ff0000">&nbsp; &nbsp;cd&nbsp;</font></i><i style="line-height: 1.5; background-color: transparent;"><font color="#ff0000">/var/www/html/workspaces-training/UCLA/workshop</font></i></div>
<div><b style="line-height: 1.5; background-color: transparent;"><br>
</b></div>
<div><b style="line-height: 1.5; background-color: transparent;">3. Create PhoneGap project</b></div>
<div><i style="line-height: 1.5; background-color: transparent;">&nbsp; &nbsp;<font color="#ff0000">phonegap create PhoneGapDay edu.ucla.phonegapday --name UCLA-PhoneGap&nbsp;</font></i></div>
</div>
<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;"><span style="line-height: 1.5; background-color: transparent;"><font color="#ff0000">&nbsp; &nbsp;</font></span><span style="background-color: transparent;">creates PhoneGap project and sets its name and application id, otherwise defaults to Hello World settings</span></div>
<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;">
<div><b style="line-height: 1.5; background-color: transparent;"><br>
</b></div>
<div><b style="line-height: 1.5; background-color: transparent;">4. Change directory to the PhoneGap project</b></div>
&nbsp; &nbsp;<font color="#ff0000">cd PhoneGapDay</font>
<div><b style="line-height: 1.5; background-color: transparent;">&nbsp; &nbsp;</b></div>
<div><b style="line-height: 1.5; background-color: transparent;">5. Add Android to the Project</b></div>
<div><i style="line-height: 1.5; background-color: transparent;">&nbsp; &nbsp;<font color="#ff0000">phonegap platform add android</font></i><span style="line-height: 1.5; background-color: transparent;"><font color="#ff0000">&nbsp; &nbsp;<br>
</font></span><span style="line-height: 1.5; background-color: transparent;">&nbsp; &nbsp;plugins containing native code will be added<br>
&nbsp; &nbsp;these can be customized to reduce file size</span>
<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;"></div>
</div>
<div><i style="line-height: 1.5; background-color: transparent;"><br>
</i></div>
</div>
<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;"><span style="line-height: 1.5; background-color: transparent;"><b>6. Add iOS to the Project</b></span></div>
<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;">
<div><span style="line-height: 1.5; background-color: transparent;"><b>&nbsp; &nbsp;</b><i><font color="#ff0000">phonegap platform add ios</font></i></span></div>
</div>
<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;">
<div><span style="line-height: 1.5; background-color: transparent;">&nbsp; &nbsp;plugins containing native code will be added<br>
&nbsp; &nbsp;these can be customized to reduce file size</span>
<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;"></div>
</div>
</div>
<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;"><span style="line-height: 1.5; background-color: transparent;"><b><br>
7. Add Crosswalk Plugin</b></span></div>
<div style="margin: 0px 0px 0px 40px; border: none; padding: 0px;">
<div>
<div><i>&nbsp; &nbsp;<font color="#ff0000">phonegap plugin add cordova-plugin-crosswalk-webview</font></i></div>
</div>
<div><br>
</div>
<div><b style="line-height: 1.5; background-color: transparent;">8. Create Android app</b></div>
<div><i style="line-height: 1.5; background-color: transparent;">&nbsp; &nbsp;<font color="#ff0000">phonegap build android</font></i></div>
<div><b style="line-height: 1.5; background-color: transparent;"><br>
</b></div>
<div><b style="line-height: 1.5; background-color: transparent;">9. Install Android app</b></div>
</div>
<div>
<div><span style="line-height: 1.5; background-color: transparent;"><i>&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp;</i></span><span style="line-height: 1.5; background-color: transparent;"><font color="#ff0000"><i>phonegap run android --verbose</i><br>
&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp; &nbsp; &nbsp;&nbsp;</font></span>Troubleshooting:<span style="line-height: 1.5; background-color: transparent;"><font color="#ff0000"><br>
</font></span><span style="line-height: 1.5; background-color: transparent;">&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; -&nbsp;Android Studio might be controlling the device<br>
&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; - The app may already be installed<br>
&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; - Reboot the device</span></div>
<div><span style="line-height: 1.5; background-color: transparent;">&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp; &nbsp; - Increase ADB connection timeout</span></div>
</div>
