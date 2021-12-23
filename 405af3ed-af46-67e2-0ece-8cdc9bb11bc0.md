# Extensions.InitialiseTags Method 
 

Initialises all tags on the given <a href="https://docs.microsoft.com/dotnet/api/system.windows.frameworkelement" target="_blank" rel="noopener noreferrer">FrameworkElement</a>, running relevant <a href="ef64fdf5-e896-8ff4-116e-379c86a535c6">Loaded(FrameworkElement, FrameworkElement)</a> functions.

**Namespace:**&nbsp;<a href="c11f30c3-964e-405b-a13d-2ad5dfce6524">MVVMUtils</a><br />**Assembly:**&nbsp;MVVMUtils (in MVVMUtils.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static void InitialiseTags(
	this FrameworkElement CC,
	bool SplitIfRaw = true
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub InitialiseTags ( 
	CC As FrameworkElement,
	Optional SplitIfRaw As Boolean = true
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void InitialiseTags(
	FrameworkElement^ CC, 
	bool SplitIfRaw = true
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member InitialiseTags : 
        CC : FrameworkElement * 
        ?SplitIfRaw : bool 
(* Defaults:
        let _SplitIfRaw = defaultArg SplitIfRaw true
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>CC</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.windows.frameworkelement" target="_blank" rel="noopener noreferrer">System.Windows.FrameworkElement</a><br />The parent <a href="https://docs.microsoft.com/dotnet/api/system.windows.frameworkelement" target="_blank" rel="noopener noreferrer">FrameworkElement</a> (i.e. a <a href="https://docs.microsoft.com/dotnet/api/system.windows.window" target="_blank" rel="noopener noreferrer">Window</a> or <a href="https://docs.microsoft.com/dotnet/api/system.windows.controls.usercontrol" target="_blank" rel="noopener noreferrer">UserControl</a>)</dd><dt>SplitIfRaw (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />When the tag is a pure <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>, determines whether or not to treat the string as a ';'-delimited array, or just as a singular, verbatim <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="https://docs.microsoft.com/dotnet/api/system.windows.frameworkelement" target="_blank" rel="noopener noreferrer">FrameworkElement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="fb70bea3-7945-28f2-f89f-c1f9090922cc">Extensions Class</a><br /><a href="c11f30c3-964e-405b-a13d-2ad5dfce6524">MVVMUtils Namespace</a><br />