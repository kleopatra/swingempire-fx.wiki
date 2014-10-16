Boolean flags are used as a quick solution for conditional code execution.

    boolean flag;
    protected void callback(V change) {
        flag = someCondition(change);
        // here we update stuff that eventually will trigger changed
    } 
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

Spot the blot? 


