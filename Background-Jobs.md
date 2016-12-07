# IntentService  
### Limations  
   * Cannot interact directly with user interface  
   * Requests be executed sequentially  
   * Request can not be interrupted  

In most cases, IntentService is the preferred way to perform simple background operations  

### Remind  
   * Override onHandleIntent() method and handle requests in it  
   * Should __NOT__ override onStartCommand() method  

### Send Requests  
   * startService()  

### Reporting work status  
   * Broadcast  

# [CursorLoader](https://developer.android.com/training/load-data-background/setup-loader.html#DefineLaunch)  
Running an async query in the background against with ContentProvider and returns the results to the Activity or FragmentActivity from which it was called  
### Usage  
   * The Activity or FragmentActivity should implements the interface LoaderManager.LoaderCallbacks<Cursor>  

```java
        public class PhotoThumbnailFragment extends FragmentActivity implements  
                              LoaderManager.LoaderCallbacks<Cursor> {  
            ...  
        }  
```
   * Call LoaderManager.initLoader() to initialize a query  

```java
        /*
         * Initializes the CursorLoader. The URL_LOADER value is eventually passed
         * to onCreateLoader().
         */
        getLoaderManager().initLoader(URL_LOADER, null, this);
```
   __Note:__ The method getLoaderManager() is only available in the Fragment class. To get a LoaderManager in a FragmentActivity, call getSupportLoaderManager()  

   * As soon as the background framework is initialized, it calls your implementation of onCreateLoader(). To start the query, return a CursorLoader from this method.  

```java
    /*
     * Callback that's invoked when the system has initialized the Loader and
     * is ready to start the query. This usually happens when initLoader() is
     * called. The loaderID argument contains the ID value passed to the
     * initLoader() call.
     */
    @Override
    public Loader<Cursor> onCreateLoader(int loaderID, Bundle bundle)
    {
        /*
         * Takes action based on the ID of the Loader that's being created
         */
        switch (loaderID) {
            case URL_LOADER:
                // Returns a new CursorLoader
                return new CursorLoader(
                            getActivity(),   // Parent activity context
                            mDataUrl,        // Table to query
                            mProjection,     // Projection to return
                            null,            // No selection clause
                            null,            // No selection arguments
                            null             // Default sort order
            );
            default:
                // An invalid id was passed in
                return null;
        }
    }
```  
   * The loader then provides the query results to your Activity or FragmentActivity in your implementation of LoaderCallbacks.onLoadFinished()  

```java
/*
 * Defines the callback that CursorLoader calls
 * when it's finished its query
 */
@Override
public void onLoadFinished(Loader<Cursor> loader, Cursor cursor) {
    ...
    /*
     * Moves the query results into the adapter, causing the
     * ListView fronting this adapter to re-display
     */
    mAdapter.changeCursor(cursor);
}
```  
   * Delete Old Cursor References  
```java
/*
 * Invoked when the CursorLoader is being reset. For example, this is
 * called if the data in the provider changes and the Cursor becomes stale.
 */
@Override
public void onLoaderReset(Loader<Cursor> loader) {

    /*
     * Clears out the adapter's reference to the Cursor.
     * This prevents memory leaks.
     */
    mAdapter.changeCursor(null);
}
```
   