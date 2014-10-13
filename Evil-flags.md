The sticky flag:

    boolean flag;
    protected void changed(T value) {
        if (flag && value == null) {
            // no-op to fix some issue 
            // because ...
            // Additional fix for some other issue: adding the '&& value == null'. 
            // because ...
            flag = false;
        } else {
            doStuff(value);
        }
    }
