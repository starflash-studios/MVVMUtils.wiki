# ComparableObservable(*T*).CompareTo Method (ComparableObservable(*T*))
 

Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

**Namespace:**&nbsp;<a href="c11f30c3-964e-405b-a13d-2ad5dfce6524">MVVMUtils</a><br />**Assembly:**&nbsp;MVVMUtils (in MVVMUtils.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	ComparableObservable<T>? Other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	Other As ComparableObservable(Of T)
) As Integer
```

**C++**<br />
``` C++
public:
virtual int CompareTo(
	ComparableObservable<T>^ Other
) sealed
```

**F#**<br />
``` F#
abstract CompareTo : 
        Other : ComparableObservable<'T> -> int 
override CompareTo : 
        Other : ComparableObservable<'T> -> int 
```


#### Parameters
&nbsp;<dl><dt>Other</dt><dd>Type: <a href="87f2f429-1d4b-5397-8cda-aa40dde40559">MVVMUtils.ComparableObservable</a>(<a href="87f2f429-1d4b-5397-8cda-aa40dde40559">*T*</a>)<br />\[Missing <param name="Other"/> documentation for "M:MVVMUtils.ComparableObservable`1.CompareTo(MVVMUtils.ComparableObservable{`0})"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />A value that indicates the relative order of the objects being compared. The return value has these meanings:
&nbsp;<table><tr><th>Value</th><th>Meaning</th></tr><tr><td>Less than zero</td><td>This instance precedes *other* in the sort order.</td></tr><tr><td>Zero</td><td>This instance occurs in the same position in the sort order as *other*.</td></tr><tr><td>Greater than zero</td><td>This instance follows *other* in the sort order.</td></tr></table>

#### Implements
<a href="https://docs.microsoft.com/dotnet/api/system.icomparable-1.compareto#System_IComparable_1_CompareTo__0_" target="_blank" rel="noopener noreferrer">IComparable(T).CompareTo(T)</a><br />

## See Also


#### Reference
<a href="87f2f429-1d4b-5397-8cda-aa40dde40559">ComparableObservable(T) Class</a><br /><a href="b8092c24-709d-f7bc-fc02-907cb331ccfe">CompareTo Overload</a><br /><a href="c11f30c3-964e-405b-a13d-2ad5dfce6524">MVVMUtils Namespace</a><br />