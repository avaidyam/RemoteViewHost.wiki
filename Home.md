# Miscellany:

To have your service use `CFPrefsImpersonateApplicationWithIdentifierAndPID(...)` and "become one with the host" (share its prefs) add this to your `Info.plist`:
```
<key>ViewService</key>
<dict>
	<key>WantsMasquerade</key>
	<true/>
</dict>
```