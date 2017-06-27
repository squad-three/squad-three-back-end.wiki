# Data Tables API

We are using the [DataTables jQuery plugin](http://datatables.net).
[DataTables has its own API](https://datatables.net/manual/api). We will
have to decide which portions of it to integrate and how it will interact
with the controller we will write for the bucket-list-item controller.

### How we access the API within our code:

In order to call methods on the API, we must first focus it on a specific
data table, like so:

`var table = $('#bucket-list').DataTable();`

There are a few different ways to access the DataTables API, which have slightly
different results. See the [DataTables API docs](https://datatables.net/manual/api)
for more info. Briefly:

``` It is important to note the difference between $( selector ).DataTable() and $( selector ).dataTable(). The former returns a DataTables API instance, while the latter returns a jQuery object.```


## Relevant DataTables API methods:

(list to come as I read through docs referenced above)

### search()

API docs: [search()](https://datatables.net/reference/api/search())

Although basic search appears to be built-in to the DataTables example, we
may want to call it to do statistics, for example.

```
var table = $('#example').DataTable();

// #myInput is a <input type="text"> element
$('#myInput').on( 'keyup', function () {
    table.search( this.value ).draw();
} );

```

We could imagine a scenario where #myInput took a range from a user of cost or time
to show only bucket list items that fit that criteria, or using this function
in the background to create an array or object that we then performed calculations
to create stats with.

### row().data()

[row().data()](https://datatables.net/reference/api/row\().data())
The row().data() is both a getter and setter method. We will likely use it to
set data within a table row upon user input, but also to get it to pass for an
API call to our Node.JS/MongoDB/Heroku back end. It returns an array or an object.
