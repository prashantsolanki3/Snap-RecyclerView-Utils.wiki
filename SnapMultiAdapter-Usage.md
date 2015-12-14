# `SnapMultiAdapter` Usage

#### Usage

* [**Create multiple `ViewHolder`.**](https://github.com/prashantsolanki3/Snap-RecyclerView-Utils/wiki/Create-ViewHolder)

* Now just initiate a `SnapMultiAdapter` and set it to `RecyclerView`. 
`SnapMultiAdapter` takes ArrayList of `SnapLayoutWrapper`.

```
ArrayList<SnapLayoutWrapper> wrappers = new ArrayList<>();

wrappers.add(new SnapLayoutWrapper(ModelHeader.class, //Model Class 
                              ViewHolderHeader.class, //Corresponding ViewHolder class
                              R.layout.item_header_layout, // Layout Id
                              1)); // Unique Integer for each ViewHolder to act as ItemType.

wrappers.add(new SnapLayoutWrapper(ModelText.class, //Model Class 
                              ViewHolderText.class, //Corresponding ViewHolder class
                              R.layout.item_simple_layout, // Layout Id
                              2)); // Unique Integer for each ViewHolder to act as ItemType.

snapMultiAdapter = new SnapMultiAdapter(this,wrappers);

snapMultiAdapter.add(data); //Add Data in the form of the specified model classes.
```

### TADA! Your `RecyclerView` is ready with multiple Layouts.

***
**Note**: There must a Unique Model for every `ViewHolder` and the item type should also be unique for each distinct `ViewHolder`