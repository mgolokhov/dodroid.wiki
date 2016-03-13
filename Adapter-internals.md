First of all an adapter is a software design pattern that allows the interface of an existing class to be used from another interface. The adapter helps two incompatible interfaces to work together, so existing class works with others without modifying their source code.

In Android world the adapter an interface and the implementation will act as a bridge between a set of data and the AdapterView that displays the data. 

<img src=https://cloud.githubusercontent.com/assets/294512/13728497/ef03d144-e92b-11e5-9fad-d128b48d5cbb.jpeg /img>

As you check [documentation](http://developer.android.com/reference/android/widget/AdapterView.html) you will see that ListView, GridView, Spinner (and many more) are subclasses of AdapterView.

In other words the adapter transforms your objects to something that can be viewed on the screen.

When you dig deeper into the API, you'll realise there are quite a few Adapter interfaces, abstract classes and implemented classes and it's a good idea to analyse it in conjunction with AdapterView hierarchy.

<img src=https://cloud.githubusercontent.com/assets/294512/13728696/bb4b6f78-e931-11e5-8332-5c929153387a.png width=400/><img src=https://cloud.githubusercontent.com/assets/294512/13730271/0dfcb450-e95c-11e5-9f31-8c9b344aa53c.png width=400/>

_View full-sized images of_ [Adapter](https://cloud.githubusercontent.com/assets/294512/13728696/bb4b6f78-e931-11e5-8332-5c929153387a.png) / [AdapterView](https://cloud.githubusercontent.com/assets/294512/13730271/0dfcb450-e95c-11e5-9f31-8c9b344aa53c.png) _hierarchy_

There are two sub-interfaces of Adapter: ListAdapter and SpinnerAdapter, which "bridges" data to ListViews (GridViews as well) and SpinnerViews respectively. Abstract BaseAdapter is a common base class of implementation for an Adapter that can be used in both ListView (by implementing the specialized ListAdapter interface) and Spinner (by implementing the specialized SpinnerAdapter interface). BaseAdapter already provides common implementations and at a minimum, you will need to implement four methods. 

<table>
<tr>
    <td>int getCount()</td>
    <td>How many items are in the data set represented by this Adapter.</td>
</tr>
<tr>
    <td>Object getItem(int position)</td>
    <td>Get the data item associated with the specified position in the data set.</td>
</tr>
<tr>
    <td>long getItemId(int position)</td>
    <td>Get the row id associated with the specified position in the list.</td>
</tr>
<tr>
    <td>View getView(int position, View convertView, ViewGroup parent)</td>
    <td>Get a View that displays the data at the specified position in the data set.</td>
</tr>
</table>


## References

https://en.wikipedia.org/wiki/Adapter_pattern

http://www.intertech.com/Blog/android-adapters-adapterviews/