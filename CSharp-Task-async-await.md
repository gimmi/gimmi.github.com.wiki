### System.Threading.ExecutionContext

* Viene catturato da tutti i metodi async di .NET
    * Es `System.Threading.Task.Run`, `System.Threading.ThreadPool.QueueUserWorkItem`, ...
* Viene memorizzato nel `System.Threading.Task` che si sta creando
* Contiene il `System.Runtime.Remoting.Messaging.CallContext`
    * Si possono memorizzare dati custom tramite `LogicalSetData` / `LogicalGetData`
* Contiene il `System.Threading.SynchronizationContext` se presente
    * `SynchronizationContext.Current` puo essere `null` (es. console apps)
* La chiamata `ConfigureAwait(continueOnCapturedContext: false)` **non** influisce sulla cattura dell' `ExecutionContext`

```
// ExecutionContext #1
// Thread #1
System.Threading.Task.Run(delegate {
    // ExecutionContext #1
    // Thread #2
});

System.Threading.ThreadPool.QueueUserWorkItem(delegate {
    // ExecutionContext #1
    // Thread #3
});
```

### System.Threading.Task

* Mantengono il valore ritornato, il valore puo essere richiesto piu volte
* Se l'esecuzione genera eccezione, viene mantenuta l'eccezione

```
var task = Task.Run(() => {
    Console.WriteLine("Run");
    return 5;
});
Console.WriteLine(task.Result);
Console.WriteLine(task.Result);

Run
5
5
```

### Deadlock

* Vedi [Esempio](https://github.com/gimmi/randomhacking/blob/master/dotnet/SpikeAsync/AsyncDeadlockTest.cs)
* Altro [Esempio](https://github.com/nunit/nunit/issues/2123)


#### Gestione eccezioni

* `Task.Result` / `Task.Wait()` tira `AggregateException`
* `AggregateException` puo essere utile nel caso di `Task.WhenAll(task1, task2).Result`
* Per restituire direttamente l'eccezione originale utilizzare `Task.GetAwaiter().GetResult()`
* `try { async }` in caso di eccezioni multiple propaga solo la prima, vedi [LINK](https://stackoverflow.com/questions/18314961)
* [LINK](https://stackoverflow.com/questions/17284517/is-task-result-the-same-as-getawaiter-getresult)
* [Vedi Esempi](https://github.com/gimmi/randomhacking/blob/master/dotnet/SpikeAsync/AsyncExceptionPropagationTest.cs)

#### ConfigureAwait

* `ConfigureAwait` only makes sense when there is an `await`; otherwise, it does nothing. [LINK](https://stackoverflow.com/a/40344759/66629)

### AsyncLocal

[LINK](https://docs.microsoft.com/en-us/dotnet/api/system.threading.asynclocal-1)

* [ExecutionContext vs SynchronizationContext](https://blogs.msdn.microsoft.com/pfxteam/2012/06/15/executioncontext-vs-synchronizationcontext/)
* [Implicit Async Context ("AsyncLocal")](http://blog.stephencleary.com/2013/04/implicit-async-context-asynclocal.html)
* [Async and Await, All the Things Your Mother Never Told You – James Clancey](https://youtu.be/jgxJbshvCXQ)
* [Async Programming - Brownfield Async Development](https://msdn.microsoft.com/en-us/magazine/mt238404.aspx)
* [Task-based Asynchronous Pattern (TAP)](https://docs.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap)
