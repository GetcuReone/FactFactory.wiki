# Versioned fact factory

A fact factory that extends the capabilities of a typical factory to versioned.
The essence of this factory is that now you can set versions for rules and specify which versions you need when prompted.

To implement this idea, the following was needed:

- Create interface [IVersionFact][i_versionedFact];
- Let's changed the [ISingleEntityOperations][v_ingleEntityOperationsFacade] logic a little;
- Feeded the [factory][versioned_fact_factory] with a new implementation.

### VersionFact

A special fact containing priority information. Thanks to him, we will find out which rule has which version.

## Related

- [How to use it?][usage]

[usage]: https://github.com/GetcuReone/FactFactory/wiki/Versioned-fact-factory-usage "Usage"
[i_versionedFact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/VersionedFactFactory/FactFactory.Versioned.Interfaces/IVersionFact.cs "IVersionFact"
[v_ingleEntityOperationsFacade]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/VersionedFactFactory/FactFactory.Versioned.Facades/SingleEntityOperations/VersionedSingleEntityOperationsFacade.cs "VersionedSingleEntityOperationsFacade"
[versioned_fact_factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/VersionedFactFactory/FactFactory.Versioned/VersionedFactFactoryBase.cs "VersionedFactFactoryBase"


### PS:

The functionality of the priority fact factory is inherited.
