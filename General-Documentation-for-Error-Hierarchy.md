## ERMRESTJS

* [ERMrest Error](../blob/formatted_error/doc/api.md#ERMrest) : <code>object</code>
   * [.ConflictError](../blob/formatted_error/doc/api.md#ERMrest.ConflictError) : All _409_ type error
        * [.IntegrityConflictError](../blob/formatted_error/doc/api.md#ermrestintegrityconflicterror)

           This subtype is defined to check following error types: 
            > 409 Conflict The request conflicts with the state of the server. update or delete on table "experiment_type" violates foreign key constraint "dataset_experiment_type_experiment_type_fkey" on table "dataset_experiment_type"
DETAIL: Key (term)=(Confocal microscope images) is still referenced from table "dataset_experiment_type".

           Checks : _violates foreign key constraint._

           Returns : _This entry cannot be deleted as it is still referenced from `referenceTable` table.
            All dependent entries must be removed before this item can be deleted._

        * [.DuplicateConflictError](../blob/formatted_error/doc/api.md#ermrestduplicateconflicterror)

           This subtype is defined to check following error types: 
            > duplicate keys
'Error 409 Conflict The request conflicts with the state of the server. Input data violates model. ERROR: duplicate key value violates unique constraint "cpm_uri_key" '
custom constraint checking. 

           Checks : _violates unique constraint._

           Returns : _The entry cannot be created/updated. Please use a different combination of `keys` for this record._



## CHAISE


   
       