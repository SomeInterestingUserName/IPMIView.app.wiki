
This is the solution for the `Cannot run program "./jre/Contents/Home/bin/java": error=2, No such file or directory` error when you try to launch a KVM console: 

```
cd /Applications/IPMIView.app/Resources/IPMIView
mkdir -p Contents/Home
cd Contents/Home
ln -s /usr/bin
```

But, most likely this will only trade that error for another:

“libiKVM64.jnilib” cannot be opened because the developer cannot be verified."

At which point you can open System Preferences -> Security (General Tab) and click `Allow Anyway` next to the message about the jnlilib that was blocked.