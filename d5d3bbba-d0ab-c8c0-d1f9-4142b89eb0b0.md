# Extensions.GetDependencyProperties Method (DependencyObject, Boolean)
 

Retrieves all <a href="https://docs.microsoft.com/dotnet/api/system.windows.dependencyproperty" target="_blank" rel="noopener noreferrer">DependencyProperty</a> values in the given *ObjElement*.

**Namespace:**&nbsp;<a href="c11f30c3-964e-405b-a13d-2ad5dfce6524">MVVMUtils</a><br />**Assembly:**&nbsp;MVVMUtils (in MVVMUtils.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<DependencyProperty> GetDependencyProperties(
	this DependencyObject DOObject,
	bool OnlyAttached = false
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetDependencyProperties ( 
	DOObject As DependencyObject,
	Optional OnlyAttached As Boolean = false
) As IEnumerable(Of DependencyProperty)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IEnumerable<DependencyProperty^>^ GetDependencyProperties(
	DependencyObject^ DOObject, 
	bool OnlyAttached = false
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetDependencyProperties : 
        DOObject : DependencyObject * 
        ?OnlyAttached : bool 
(* Defaults:
        let _OnlyAttached = defaultArg OnlyAttached false
*)
-> IEnumerable<DependencyProperty> 

```


#### Parameters
&nbsp;<dl><dt>DOObject</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.windows.dependencyobject" target="_blank" rel="noopener noreferrer">System.Windows.DependencyObject</a><br />The element to retrieve properties in.</dd><dt>OnlyAttached (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />Whether or not the property must be attached to be returned.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">IEnumerable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.windows.dependencyproperty" target="_blank" rel="noopener noreferrer">DependencyProperty</a>)<br />An <a href="https://docs.microsoft.com/dotnet/api/system.collections.ienumerable" target="_blank" rel="noopener noreferrer">IEnumerable</a> of type <a href="https://docs.microsoft.com/dotnet/api/system.windows.dependencyproperty" target="_blank" rel="noopener noreferrer">DependencyProperty</a>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="https://docs.microsoft.com/dotnet/api/system.windows.dependencyobject" target="_blank" rel="noopener noreferrer">DependencyObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="fb70bea3-7945-28f2-f89f-c1f9090922cc">Extensions Class</a><br /><a href="59d3b42c-a773-ad30-2412-12a49f8dc3a5">GetDependencyProperties Overload</a><br /><a href="c11f30c3-964e-405b-a13d-2ad5dfce6524">MVVMUtils Namespace</a><br />