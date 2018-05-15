Often you need to send parameters from JavaScript into Java
```java
public class MyPlugin extends CordovaPlugin {
    private static final String METHOD_1 = "method1";
    private static final String METHOD_2 = "method2";
 
    @Override
    public boolean execute(String action, CordovaArgs args, CallbackContext callbackContext) throws JSONException {
        if (METHOD_1.equals(action)) {
            method1(args.getBoolean(0), callbackContext);
        } else if (METHOD_2.equals(action)) {
            method2(args.getString(0), args.getBoolean(1), callbackContext);
        } else {
            return false;
        }
        return true;
    }

    protected void method1(boolean flag, CallbackContext callbackContext) {
        // method1 implementation
    }

    protected void method2(String id, boolean flag, CallbackContext callbackContext) {
        // method2 implementation
    }
    ...
}
```

`ReflectiveCordovaPlugin` does argument parsing for you, no extra code is required:
```java
public class MyPlugin extends ReflectiveCordovaPlugin {
    @CordovaMethod
    protected void method1(boolean flag, CallbackContext callbackContext) {
        // method1 implementation
    }
    
    @CordovaMethod
    protected void method2(String id, boolean flag, CallbackContext callbackContext) {
        // method2 implementation
    }
    ...
}
```

Reference and value types are supported, as well as `JSONObject` and `JSONArray`. If parameter type is incompatable with value `JSONException` is fired as expected.
