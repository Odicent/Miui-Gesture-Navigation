<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover"><title>GestureNav README</title>
<meta name="claude:search" content="README for GestureNav, a Magisk module for MIUI gesture navigation with third-party launchers. It lists features, requirements, installation, default gestures, commands and limitations. A plain readable documentation page.">
</head><body>
<h1>GestureNav</h1>
<p>A Magisk module for using MIUI gesture navigation with third-party launchers, with extra gestures, floating windows and a WebUI.</p>
<p>Built for the <strong>Redmi 10 2022 (selene), MIUI 14, Android 13</strong>. Other devices are untested.</p>
<blockquote>
<p><strong>Warning:</strong> This module changes navigation behaviour on a rooted device. Keep a way to disable Magisk modules (such as safe mode or recovery) and use it at your own risk.</p>
</blockquote>
<h2>Features</h2>
<ul>
<li>MIUI's own full-screen gestures on other launchers, through the bundled FuckMiuiGesture hook</li>
<li>Remappable edge, gesture bar, status bar and bottom-corner gestures</li>
<li>Open the current app, or pick one from a list, in a floating window</li>
<li>App switching by swiping sideways on the gesture bar</li>
<li>System flashlight toggle</li>
<li>Excluded apps (Call of Duty Mobile, Magisk and WebUI apps by default)</li>
<li>WebUI for all settings</li>
</ul>
<h2>Requirements</h2>
<ul>
<li>Magisk</li>
<li>LSPosed, Vector or a compatible framework, for the MIUI gesture hook</li>
<li><a href="https://github.com/5ec1cff/KsuWebUIStandalone">KsuWebUIStandalone</a> or WebUI X, for the WebUI and the floating app list</li>
</ul>
<h2>Installation</h2>
<ol>
<li>Download the latest zip from Releases.</li>
<li>Flash it in Magisk. The navigation buttons are restored during install.</li>
<li>Enable the FuckMiuiGesture hook in LSPosed/Vector with its recommended scope.</li>
<li>Reboot.</li>
<li>Select <strong>Full screen gestures</strong> in MIUI settings.</li>
</ol>
<p>The installer skips the hook app if it is already installed.</p>
<h2>Default gestures</h2>
<div class="x"><table>
<thead>
<tr>
<th>Gesture</th>
<th>Action</th>
</tr>
</thead>
<tbody>
<tr>
<td>Right edge, swipe in and hold</td>
<td>Flashlight</td>
</tr>
<tr>
<td>Left edge, swipe in and hold</td>
<td>Floating app list</td>
</tr>
<tr>
<td>Bottom-left corner, swipe down</td>
<td>Back</td>
</tr>
<tr>
<td>Bottom-right corner, swipe down</td>
<td>Quick settings</td>
</tr>
<tr>
<td>Gesture bar, swipe sideways</td>
<td>Switch apps</td>
</tr>
<tr>
<td>Gesture bar, swipe to the top 30%</td>
<td>Float the current app</td>
</tr>
<tr>
<td>Gesture bar, double-tap</td>
<td>Screenshot</td>
</tr>
<tr>
<td>Status bar, double-tap</td>
<td>Lock screen</td>
</tr>
</tbody>
</table></div>
<p>"Hold" means a swipe lasting at least 400 ms; the action runs when you lift.</p>
<p>Back, Home and Recents come from MIUI itself.</p>
<h2>Available actions</h2>
<p><code>back</code> <code>home</code> <code>recents</code> <code>switch</code> <code>floating</code> <code>floatlist</code> <code>flashlight</code> <code>notifications</code> <code>quicksettings</code> <code>screenshot</code> <code>lock</code> <code>playpause</code> <code>next</code> <code>previous</code> <code>mute</code> <code>volume_up</code> <code>volume_down</code> <code>rotate</code> <code>cts</code> <code>none</code></p>
<p><code>cts</code> needs a separate Circle to Search module that provides the <code>cts</code> command.</p>
<h2>Configuration</h2>
<p>Tap the module's <strong>Action</strong> button in Magisk to open the WebUI. Settings are stored in <code>/data/adb/gnav/config.conf</code>.</p>
<p>Without a WebUI app, the Action button turns the extra gestures on or off.</p>
<h2>Commands</h2>
<pre><code class="language-sh">su -c gnav status    # daemon and navigation state
su -c gnav on        # start extra gestures
su -c gnav off       # stop extra gestures
su -c gnav torch     # toggle the flashlight
su -c gnav buttons   # restore navigation buttons
su -c gnav log       # recent log entries
</code></pre>
<h2>Uninstalling</h2>
<ol>
<li>Run <code>su -c gnav buttons</code>.</li>
<li>Remove the module in Magisk.</li>
<li>Disable or uninstall the hook app.</li>
<li>Reboot.</li>
</ol>
<h2>Known limitations</h2>
<ul>
<li>Gestures are detected by watching touch input, so the app underneath also receives the touch.</li>
<li>App switching uses the normal app-open animation, with no finger-following preview.</li>
<li>Floating window size depends on the ROM. Adjust the bounds in the WebUI if needed.</li>
</ul>
<h2>Reporting issues</h2>
<p>Include your device, ROM and Android version, the gesture that failed, and the output of <code>su -c gnav log</code>.</p>
<h2>Credits</h2>
<ul>
<li><strong>ŌƊÎÇËŊT</strong>: project and testing</li>
<li><strong>FuckMiuiGesture</strong> by hcgstudio: MIUI gesture hook</li>
<li><strong>XGesture</strong>: inspiration for the swipe actions</li>
<li>Built with help from <strong>Claude</strong></li>
</ul>
</body></html>
