Boolean flags are used as a quick solution for conditional code execution in indirectly connected parts of code.  

    boolean flag;
    protected void callback(V change) {
        if (someCondition(change)) {
            flag = true;
        } 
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

Hint: this is the only place where the flag is reset to false.

