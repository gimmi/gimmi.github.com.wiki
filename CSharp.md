### Async/Await

```
using System.Threading;

ExecutionContext ec = ExecutionContext.Capture();
// Cattura vari oggetti di contesto tra cui:
// * SynchronizationContext.Current (se != null)
// * CallContext

// This code run with execution context 'ec'

ExecutionContext.Run(ec, () => {
    // continuation code
    // This code run with execution context 'ec'
}, null);
```

TODO ConfigureAwait(continueOnCapturedContext: false)

#### Links

* [ExecutionContext vs SynchronizationContext](https://blogs.msdn.microsoft.com/pfxteam/2012/06/15/executioncontext-vs-synchronizationcontext/)
* [Implicit Async Context ("AsyncLocal")](http://blog.stephencleary.com/2013/04/implicit-async-context-asynclocal.html)
