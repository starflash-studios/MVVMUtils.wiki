# ValueConverter(*TFrom*, *TTo*).CanForwardWhenNull Property 
 

Indicates whether the <a href="947af247-4288-a25b-3dfa-3af006b419d7">ValueConverter(TFrom, TTo)</a> supports nullified forwards conversions (from a null reference (`Nothing` in Visual Basic) to type *TTo*).

**Namespace:**&nbsp;<a href="c11f30c3-964e-405b-a13d-2ad5dfce6524">MVVMUtils</a><br />**Assembly:**&nbsp;MVVMUtils (in MVVMUtils.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public virtual bool CanForwardWhenNull { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property CanForwardWhenNull As Boolean
	Get
```

**C++**<br />
``` C++
public:
virtual property bool CanForwardWhenNull {
	bool get ();
}
```

**F#**<br />
``` F#
abstract CanForwardWhenNull : bool with get
override CanForwardWhenNull : bool with get
```


#### Property Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>

## See Also


#### Reference
<a href="947af247-4288-a25b-3dfa-3af006b419d7">ValueConverter(TFrom, TTo) Class</a><br /><a href="c11f30c3-964e-405b-a13d-2ad5dfce6524">MVVMUtils Namespace</a><br />