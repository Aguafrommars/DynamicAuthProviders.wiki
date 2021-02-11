# Aguacongas.AspNetCore.Authentication.RavenDb

To use the RavenDb store instead of EntityFramework:

* add a package reference to Aguacongas.AspNetCore.Authentication.RavenDb in your project.
* use one of AddRavenDbStorekStoreextension method to setup your repository.

We need a `IDocumentStore`to be registered in DI. 

```cs
// Add authentication
            var authBuilder = services
                .AddAuthentication();

// Add the magic
var dynamicBuilder = authBuilder
    .AddDynamic<SchemeDefinition>()
    .AddRavenDbStorekStore();

// Add the ravendb document store
service.AddSingleton(p => new DocumentStore()
{
    // Define the cluster node URLs (required)
    Urls = new[] { "http://your_RavenDB_cluster_node", 
                    /*some additional nodes of this cluster*/ },

    // Define a client certificate (optional)
    Certificate = new X509Certificate2("C:\\path_to_your_pfx_file\\cert.pfx"),
    Database = "SchemeDefinition"

// Initialize the Document Store
}.Initialize());
```