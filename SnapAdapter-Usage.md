# `SnapAdapter` Usage

#### Usage

* [Create a `ViewHolder`](https://github.com/prashantsolanki3/Snap-RecyclerView-Utils/wiki/Create-ViewHolder).

* Thats All. Now just initiate the `SnapAdapter` and set it to `RecyclerView`.

```Java
adapter = new SnapAdapter<>(this, //Content
                SimpleProduct.class, //Model Class
                R.layout.item_social_button, // Item Layout Id
                ViewHolderProduct.class); // ViewHolder Class

recyclerView.setAdapter(adapter);

adapter.add(data); // Add recyclerView Items.
```

## TADA! Your `RecyclerView` is Ready!