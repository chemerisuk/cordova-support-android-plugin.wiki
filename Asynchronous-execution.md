Cordova best practise is to invoke time-consuming logic in a separate thread:
```java
public class MyPlugin extends CordovaPlugin {
    private static final String METHOD_1 = "method1";
 
    @Override
    public boolean execute(String action, CordovaArgs args, CallbackContext callbackContext) throws JSONException {
        if (METHOD_1.equals(action)) {
            method1(args.getBoolean(0), callbackContext);
        } else {
            return false;
        }
        return true;
    }

    protected void method1(boolean flag, CallbackContext callbackContext) {
        cordova.getThreadPool().execute(new Runnable {
            @Override
            public void run() {
                // time-consuming method1 implementation
            }
        });
    }
}
```

`@CordovaMethod` has special `async` flag that allows to make the same:

```java
public class MyPlugin extends ReflectiveCordovaPlugin {
    @CordovaMethod(async = true)
    protected void method1(boolean flag, CallbackContext callbackContext) {
        // time-consuming method1 implementation
    }
}
```
