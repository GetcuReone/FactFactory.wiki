# Priority fact factory

A fact factory that extends the capabilities of a typical factory to prioritization.
The essence of this factory is that now you can independently determine which rule has priority.

To implement this idea, the following was needed:

- Create interface [IPriorityFact][i_priorityFact];
- Let's changed the [ISingleEntityOperations][p_ingleEntityOperationsFacade] logic a little;
- Feeded the [factory][priority_fact_factory] with a new implementation.

### PriorityFact

A special fact that contains priority information. Thanks to him, we will find out which rule has priority.

## Related

- [How to use it?][usage]

[usage]: https://github.com/GetcuReone/FactFactory/wiki/Priority/Priority-fact-factory-usage "Usage"
[i_priorityFact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/PriorityFactFactory/FactFactory.Priority.Interfaces/IPriorityFact.cs "IPriorityFact"
[p_ingleEntityOperationsFacade]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/PriorityFactFactory/FactFactory.Priority.Facades/SingleEntityOperations/PrioritySingleEntityOperationsFacade.cs "PrioritySingleEntityOperationsFacade"
[priority_fact_factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/PriorityFactFactory/FactFactory.Priority/PriorityFactFactoryBase.cs "PriorityFactFactoryBase"
