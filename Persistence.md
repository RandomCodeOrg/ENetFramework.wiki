## What's a PersistenceProvider?

You can use the `[PersistenceProvider]` attribute to publish your data context as a managed resource. As a result you will be able to inject it into other managed resources and the container will automatically manage the commits and rollbacks of your data modifications.

## Example
### Type structure
![Persistence Setup](https://github.com/RandomCodeOrg/ENetFramework/raw/doc/images/classdiagrampersistence.png)
The class diagram above shows the setup we will use for this example. The `SessionController` is a managed resource that is going to write page visits to an underlying database using the injected implementation of `IMyDataContext`. The implemation of this interface is given by the class named `MyDataContext` that also inherits from `System.Data.DbContext` and applies the `PersistenceProviderAttribute` attribute.

Normally the application container will not inject objects of managed resources directly but rather use a proxy object. The proxy object will then determine the actual object to be used and redirect all calls to this instance. The following class diagram<sup>*</sup> shows the structure during runtime when the container created the necessary proxy types.

![Persistence Setup with generated proxy](https://github.com/RandomCodeOrg/ENetFramework/raw/doc/images/peristencewithproxies.png)

<sub>*) Inheritance and attribute relationships were omitted for better readability</sub>

### Call behavior 
Lets assume you would normally implement the `MyDataContext.AddVisitor` method in a way given by the following sequence diagram.

![Sequence diagram for unmanaged calls](https://github.com/RandomCodeOrg/ENetFramework/blob/doc/images/normalseq.png?raw=true)

You would make some data changes and then write them to the database using `DbContext.SaveChanges()`. This means that you have to manage commits and rollbacks by yourself. But if the implementation of your database context applies the  `[PersistenceProvider]` attribute, the container will handle this issue for you. In this case you should avoid calling `DbContext.SaveChanges()` because this will be done automatically. The actual behavior, orchestrated by the application container, will look similar to this:

![Sequence diagram for unmanaged calls](https://github.com/RandomCodeOrg/ENetFramework/blob/doc/images/persistenceseq.png?raw=true)