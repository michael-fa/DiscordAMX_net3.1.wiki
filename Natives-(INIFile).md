[Home](Home) ▸ [Natives](Natives) ▸ **INIFile**

#### <a name="INI_Open">`INI_Open(file path[])`</a>
>* **Parameters:**
>    * `filepath`: The path to the file.. must be inside '/scriptfiles/'!
>* **Returns:**
>    * The fileid on success, -1 on error.

***

#### <a name="INI_Close">INI_Close`(fileid)`</a>
>* **Parameters:**
>    * `fileid`: The fileid that has been opened previously.
>* **Returns:**
>    * 1 on success, 0 on failure.

#### <a name="INI_Write">INI_Write`(fileid, key[], data[], section[])`</a>
>* **Parameters:**
>    * `fileid`: The fileid of the opened file.
>    * `key[]`: The key to write data at.
>    * `data[]`: The data to write.
>    * `section[]`: The section to write exactly at.
>* **Returns:**
>    * 1 on success. 0 on failure.

#### <a name="INI_Read">INI_Read`(fileid, key[], section[], destination[])`</a>
>* **Parameters:**
>    * `fileid`: The fileid of the opened file.
>    * `key[]`: The key to write data at.
>    * `section[]`: The section where to get the key from.
>    * `destination[]`: The destination to retrieve the data.
>* **Returns:**
>    * 1 on success. 0 on failure.

#### <a name="INI_Read">INI_KeyExists`(fileid, key[])`</a>
>* **Parameters:**
>    * `fileid`: The fileid of the opened file.
>    * `key[]`: The key to write data at.
>    * `section[]`: The section where to get the key from.
>    * `destination[]`: The destination to retrieve the data.
>* **Returns:**
>    * 1 on success. 0 on failure.