As a general good workflow to keep in mind when saving large files as zarr stores broken up by time ranges:
* In order to save out a zarr store, the data must be a Dataset, not a Datarray
* To save yourself later down the line and not freeze Dask by asking it to save something too large, I'd recommend:
* Creating a separate dataset for each array you would like to save out as z-store
* Within each dataset you create, use the same variable name
* For example: these are two separate arrays saved into two separate DS, but with the same name 'thetao'

![image](https://github.com/user-attachments/assets/3ef9688b-348f-488b-bf6c-ed7746410661)

* Save the datasets as two different zarr files
* This way, when you open the files later, you can use xr.open_mfdataset('path/to/zarrs', engine='zarr')
     * the engine='zarr' will open all the zarrs in that directory and automatically concatenate across a common dimension (time) if for all zarr files that were saved with the same variable name

Good time saver instead of loading in individual files and concatenating them manually.