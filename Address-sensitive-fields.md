Certain CLR structures have fields that depend on the address of the structure. Therefore, if the structure is dereferenced, it causes the previously mentioned field to be invalid as the structure was copied when it was dereferenced.

The following fields and accessors are address-sensitive:

* `FieldDesc`
* * `MethodTableOfEnclosingClass`
* * `Name`
* * `Size`

* `MethodDesc`
* * `Name`
* * `Function`

* `MethodTable`
* * `Canon`

* `EEClass`
* * `LayoutInfo`
* * `PackedFields`
* * `FieldDescList`
* * `MethodDescChunkList`
