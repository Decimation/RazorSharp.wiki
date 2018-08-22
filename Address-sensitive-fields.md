Certain CLR structures have fields that depend on the address of the structure. Therefore, if the structure is dereferenced, it causes the previously mentioned field to be invalid as the structure was copied when it was dereferenced.

The following fields and accessors are address-sensitive:

* `FieldDesc`
* * `MethodTableOfEnclosingClass`
* * `Size`
* * `FieldInfo` (for retrieving the FieldInfo)

* `MethodDesc`
* * `MethodInfo` (for retrieving the MethodInfo)
* * `SizeOf`

* `MethodTable`
* * `Canon`

* `EEClass`
* * `LayoutInfo`
* * `PackedFields`
* * `FieldDescList`
* * `MethodDescChunkList`

* `IHeapObject`
* * `Header`

* `HeapObject`
* * `Header`

* `ArrayObject`
* * `Header`

* `StringObject`
* * `Header`