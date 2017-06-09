  A delegate is a type-safe object that points to another method (or possibly a list of
methods) in the application, which can be invoked at a later time. Specifically, a delegate maintains three
important pieces of information.
* The address of the method on which it makes calls
* The parameters (if any) of this method
* The return type (if any) of this method

C# delegate type definition results in a sealed class with three compiler-generated
methods whose parameter and return types are based on the delegate’s declaration. Do note that the class derives from System.MulticastDelegate and System.Delegate.
* Delegate class represents individual pointer to specific method
* MultiCast functionality lets you group delegetes to enable multicasting

The following pseudocode approximates the basic pattern:

// This is only pseudo-code!<br/>
public sealed class DelegateName : System.MulticastDelegate<br/>
{<br/>
public **delegateReturnValue** Invoke(**allDelegateInputRefAndOutParams**);<br/>
public IAsyncResult BeginInvoke(**allDelegateInputRefAndOutParams**,
AsyncCallback cb, object state);<br/>
public **delegateReturnValue** EndInvoke(**allDelegateRefAndOutParams**,<br/>
IAsyncResult result);<br/>
}<br/>
<br/>
Example:<br/>
// This delegate can point to any method, taking two integers and returning an integer.<br/>
public delegate int BinaryOp(int x, int y);<br/>

sealed class **BinaryOp** : System.MulticastDelegate<br/>
{<br/>
public **int** Invoke(**int x, int y**);<br/>
public IAsyncResult BeginInvoke(**int x, int y,**<br/>
AsyncCallback cb, object state);<br/>
public **int** EndInvoke(IAsyncResult result);<br/>
}<br/>