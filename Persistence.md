## What's a PersistenceProvider?

You can use the `[PersistenceProvider]` attribute to publish your data context as a managed resource. As a result you will be able to inject it into other managed resources and the container will automatically manage the commits and rollbacks of your data modifications.

## Example

![Persistence Setup](https://github.com/RandomCodeOrg/ENetFramework/raw/doc/images/classdiagrampersistence.png)