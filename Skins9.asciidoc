= Changes Due to Pulling Skins into Public

This is a kind-of log while moving my experiments to jdk9. As many of them involve alternatives/hacks deeper down controls-zoo - replacing Skins and/or Behaviors - I'm constantly stumbling into new pits (all my fault, doing dark magic in forbidden realms) 

== TableView

==== TableHeaderRow 

did make it into public scope, while it's accessor in TableViewSkin didn't. There's a dirty way out, mis-using its factory method to store an alias:

[source, java]
----
public static class MyTableViewSkin<T> extends TableViewSkin<T> {

    private TableHeaderRow header;
    
    /**
     * @param control
     */
    public MyTableViewSkin(TableView<T> control) {
        super(control);
    }

    /**
     * Implemented to grab header. Super method is 
     * package and final.
     * @return
     */
    public TableHeaderRow getTableHeader() {
        return header;
    }

    @Override
    protected TableHeaderRow createTableHeaderRow() {
        header = super.createTableHeaderRow();
        return header;
    }
}
---- 

Some convenience methods, f.i.

[source, java]
---- 
TableColumnHeader getColumnHeaderFor(final TableColumnBase<?,?> col) {...}
----

changed to package-private (TableColumnHeader itself is public). No way out except a complete re-implementation - didn't try, though, there might be some stumbling blocks on the way.

