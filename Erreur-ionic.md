
ERREUR >>* What went wrong:
Execution failed for task ':app:processDebugResources'.
> Failed to execute aapt
************************
SOLUTION 
Ajouter dans le repertoire :  platforms/app/src/main/res/values/strings.xml and add: 
<string name="fb_app_id">2411676972179277</string>
    <string name="fb_app_name">SURFnGO</string>
&& config 
 <plugin name="cordova-plugin-facebook4" spec="3.2.0">
        <variable name="APP_ID" value="2411676972179277" />
        <variable name="APP_NAME" value="SURFnGO" />
        <variable name="FACEBOOK_ANDROID_SDK_VERSION" value="4.38.1" />
    </plugin>

