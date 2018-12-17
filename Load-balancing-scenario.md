# Load balancing scenario

The package contains two version of the dynamic manager: `PersistentDynamicManager<TSchemeDefinition>` and `NoPersistentDynamicManager<TSchemeDefinition>`.

You can use an instance `NoPersistentDynamicManager<TSchemeDefinition>` to update the schemes configuration locally when receiving a notification sent by the Pub/Subscribe mechanisme of your choice :

``` csharp
public class SchemeChangeSubscriber
{
    private readonly NoPersistentDynamicManager<SchemeDefinition> _manager;
    private readonly IDynamicProviderStore<SchemeDefinition> _store;

    public SchemeChangeSubscriber(NoPersistentDynamicManager<SchemeDefinition> manager, IDynamicProviderStore<SchemeDefinition> store)
    {
        _manager = manager;
        _store = store;
    }

    /// <summary>
    /// Called when scheme change.
    /// </summary>
    /// <param name="change">The change.</param>
    /// <returns></returns>
    public async Task OnSchemeChange(SchemeChange change)
    {
        SchemeDefinition definition = null;
        if (change.Kind == SchemeChangeKind.Deleted || (definition = await _store.FindBySchemeAsync(change.Scheme)) == null)
        {
            await _manager.RemoveAsync(change.Scheme);
        }
        else if (change.Kind == SchemeChangeKind.Added)
        {
            await _manager.AddAsync(definition);
        }
        else
        {
            await _manager.UpdateAsync(definition);
        }
    }
}

public enum SchemeChangeKind
{
    Added,
    Updated,
    Deleted
}

public class SchemeChange
{
    public string Scheme { get; set; }
    public SchemeChangeKind Kind { get; set; }
}
```