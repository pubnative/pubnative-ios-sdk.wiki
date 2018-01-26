* [Download](https://github.com/pubnative/pubnative-ios-sdk/releases) **Pubnative.framework** file and add it to your app. For this: 
1. Simply drag and drop the **Pubnative.framework** file to **Embedded Binaries** section on project configuration page.
2. Select your target and navigate to the **Build Phases**. Then, add a **Run Script** step to your build steps.

![](https://github.com/pubnative/pubnative-ios-sdk/blob/master/wiki-images/Add-Run-Script.png)

3. Put it after your step to Embed Frameworks, set it to use `/bin/sh` and enter the following script:

```shell
APP_PATH="${TARGET_BUILD_DIR}/${WRAPPER_NAME}"

find "$APP_PATH" -name 'Pubnative.framework' -type d | while read -r FRAMEWORK
do
    FRAMEWORK_EXECUTABLE_NAME=$(defaults read "$FRAMEWORK/Info.plist" CFBundleExecutable)
    FRAMEWORK_EXECUTABLE_PATH="$FRAMEWORK/$FRAMEWORK_EXECUTABLE_NAME"
    echo "Executable is $FRAMEWORK_EXECUTABLE_PATH"

    EXTRACTED_ARCHS=()

    for ARCH in $ARCHS
    do
        echo "Extracting $ARCH from $FRAMEWORK_EXECUTABLE_NAME"
        lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
        EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
    done

    echo "Merging extracted architectures: ${ARCHS}"
    lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
    rm "${EXTRACTED_ARCHS[@]}"

    echo "Replacing original executable with thinned version"
    rm "$FRAMEWORK_EXECUTABLE_PATH"
    mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"

done
```
***
**[<- Requirements](https://github.com/pubnative/pubnative-ios-sdk/wiki/Requirements)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Configure the iOS SDK](https://github.com/pubnative/pubnative-ios-sdk/wiki/Configure-the-iOS-SDK)**