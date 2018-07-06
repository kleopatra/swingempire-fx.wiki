Recently stumbled across a patch of smelly code:

    private ObjectProperty<ObservableList<T>> items = new SimpleObjectProperty<ObservableList<T>>(this, "items") {
        @Override protected void invalidated() {
            // FIXME temporary fix for RT-15793. This will need to be
            // properly fixed when time permits
            if (getSelectionModel() instanceof ComboBoxSelectionModel) {
                ((ComboBoxSelectionModel<T>)getSelectionModel()).updateItemsObserver(null, getItems());
            }
            if (getSkin() instanceof ComboBoxListViewSkin) {
                ComboBoxListViewSkin<?> skin = (ComboBoxListViewSkin<?>) getSkin();
                skin.updateListViewItems();
            }
        }
    };

Both the selectionModel and the skin must (and do!) listen to changes of the items property to update their own state appropriately. So why is the owner of the property going dirty by calling private (the public scope of skin's method is just a technicality due to living in another package, intention is private as well) update methods in collaborators?

[JDK-8113769 (was: RT-15793)](https://bugs.openjdk.java.net/browse/JDK-8113769) comes with an example (yeah, like them, too :-), its guts:

    ListView listView = new ListView();
    ObservableList list = FXCollections.observableArrayList();
    listView.setItems(list);
    list.add("toto");

The snippet replaces the view's items with another list and then add an item to the newList: it didn't show up before adding the smelly code at the beginning. The evaluation in the report pin-pointed the reason to replacing one empty list (that's internally created in the listView's parameterless constructor) by another empty list. In fact it happens with any new list with

    list.equals(listView.getItems());

Natural suspect was the property itself. Adding a ChangeListener revealed that it didn't fire a changeEvent when replacing the list. ObjectPropertyBase notification handling looks unsuspicious: 

    public void set(T newValue) {
        ...
        if (value != newValue) {
            value = newValue;
            markInvalid();
        }
    }

    private void markInvalid() {
        if (valid) {
            valid = false;
            invalidated();
            fireValueChangedEvent();
        }
    }

It is firing on change of identity, isn't it? So why don't we receive it? Digging deeper into the notification chain. PropertyBase delegates change notifications to ExpressionHelper:

    protected void fireValueChangedEvent() {
        final T oldValue = currentValue;
        currentValue = observable.getValue();
        final boolean changed = (currentValue == null)? (oldValue != null) : !currentValue.equals(oldValue);
        if (changed) {
            try {
                listener.changed(observable, oldValue, currentValue);
            } catch (Exception e) {
                Thread.currentThread().getUncaughtExceptionHandler().uncaughtException(Thread.currentThread(), e);
            }
        }
    }
 
Bingo! Finally found the reason: no event fired if the currentValue.equals(oldValue). That's not unreasonable in most use-cases, but deadly in list-valued properties because secondary listeners (those listening to the value) can't be re-wired to the new value. 

With that result, we could argue a usage error in collaborators' code - they simply must not use a ChangeListener for observing list-valued properties. Done, throwing ball back to client code and leaning back. 

Also, the temporary fix (living a long life since 2011, as many FIXME's do :-) above isn't a solution. It's brittle to try to know all potential listening collaborators and [somehow failed JDK-8095404 (was: RT-38731)](https://bugs.openjdk.java.net/browse/JDK-8095404).

Then, what **IS** a solution? 

ListProperty comes to mind and partial support: it's intended to fire on identity check (and does after fixing [JDK-8094799 (was: RT-38770)](https://bugs.openjdk.java.net/browse/JDK-8094799). So the task is to somehow adapt/bind the listValued property to a listProperty and only listen/talk to the latter. 

The magic resides in listening to invalidation (vs change) - those are fired always. For read-only adapters it's fine to bind the listProperty:

    listProperty.bind(listValuedProperty);

For writable listProperties, simple bidi-binding doesn't work though. We need an additional invalidationListener on top, something like: 

    public static <T> ListProperty<T> listProperty(final Property<ObservableList<T>> property) {
        Objects.requireNonNull(property, "property must not be null");
        ListProperty<T> adapter = new ListPropertyBase<T>() {
            // PENDING JW: need weakListener?
            private InvalidationListener hack15793;
            {
                Bindings.bindBidirectional(this, property);
                hack15793 = o -> {
                    ObservableList<T> newItems =property.getValue();
                    ObservableList<T> oldItems = get();
                    // force rewiring to new list if equals
                    boolean changedEquals = (newItems != null) && (oldItems != null) 
                            && newItems.equals(oldItems);
                    if (changedEquals) {
                        set(newItems);
                    }
                };
                property.addListener(hack15793);
            }
            
            @Override
            public Object getBean() {
                return null; // virtual property, no bean
            }

            @Override
            public String getName() {
                return property.getName();
            }
            
            @Override
            protected void finalize() throws Throwable {
                try {
                    Bindings.unbindBidirectional(property, this);
                    property.removeListener(hack15793);
                } finally {
                    super.finalize();
                }
            }

        };
        return adapter;
    }

Definitely. Not. Nice.

Lessons learnt:

- don't use list-valued properties, instead use listProperties
- don't use a ChangeListener on a list-valued property if you
are interested in content-listening, instead use an invalidationListener
- don't raw bidi-bind listProperty to a listValued ObjectProperty, instead
- either: bind to listValued property (if the listProperty can be read-only)
- or: additionally add an InvalidationListener that updates the value
of the listProperty in case the new value is equals  

What could core FX do?

- support configuration option to force properties into firing on identity change (that's what JGoodies does)
- guarantee to use that option in all api that exposes list-valued properties
- change api and replace all Property<ObservableList> by ListProperty (not likely)  


