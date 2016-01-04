#### Before enabling Auto Empty RecyclerView Layout do set up your RecyclerView by following [Alternate Layout Support](https://github.com/prashantsolanki3/Snap-RecyclerView-Utils/wiki/Alternate-Layout-Support)

* Enable Auto Empty RecyclerView Layout Handling. 

`adapter.setAutoEmptyLayoutHandling(true);`

* Set Empty RecyclerView Layout. 

`adapter.setEmptyView(emptyView or emptyLayoutId);`

* Explicitly show Empty Layout. 

`adapter.shwowEmptyLayout()`

* Hide Layout

`adapter.hideAlternateLayout();`