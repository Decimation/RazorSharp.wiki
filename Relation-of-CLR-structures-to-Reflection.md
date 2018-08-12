| Reflection  | CLR |
| ------------- | ------------- |
| `FieldInfo.MetadataToken`  | `FieldDesc.MemberDef`  |
| `FieldInfo.FieldHandle.Value`  | `FieldDesc*`  |
| `MethodInfo.MethodHandle.Value`  | `MethodDesc*`  |
| `CorElementType`	|	`FieldDesc.Type`|
| `Type.TypeHandle.Value` | `MethodTable*` |
| `Type.Attributes` | `EEClass.TypeAttributes`|
| `Marshal.SizeOf` | `EEClass.NativeSize`|