## Updating to a newer version of the Sling IDE Tooling

* Change `com.adobe.granite.ide.target-definition/com.adobe.granite.ide.target-definition.target` to point to the desired update site and features to make sure the right version is pulled in at build time
* Change `com.adobe.granite.ide.feature/feature.xml` to require at least the above referenced version to make sure the right version is available at installation time