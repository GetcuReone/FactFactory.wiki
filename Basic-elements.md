# Basic elements

## Fact

A fact is some information about something. Central to the entire library. This is exactly what you will be using the entire tool for. 

- any fact in the library must inherit from interface [IFact][i_fact]
- [FactBase][b_fact] - default implementation.

## FactType

Information about the type of fact. This element is key for building a decision tree.

- any fact type in the library must inherit from interface [IFactType][i_factType]
- [FactType][b_factType] - default implementation.

## FactRule

An instruction that contains information about “how to calculate a fact”, “which fact can be calculated” and “with the help of which facts can be calculated”.

- any rule in the library must inherit from interface [IFactRule][i_factRule]
- [FactRuleBase][b_factRule] - default implementation.

## FactRuleCollection

Collection of rules. The main task of this element is to "keep track of the uniqueness of the rules in the collection".

- any rule collection in the library must inherit from interface [IFactRuleCollection][i_factRuleCollection]
- [FactRuleCollectionBase][b_factRuleCollection] - default implementation.

## WantAction

Instructions that contain information about "what facts you need" and "how to give them to you".

- any wantAction in the library must inherit from interface [IWantAction][i_WantAction]
- [WantActionBase][b_WantAction] - default implementation.

## TreeBuildingOperations

An object containing information on how to build a decision tree.

- Must be inherited from [ITreeBuildingOperations][i_treeBuildingOperations]
- [TreeBuildingOperationsFacade][b_treeBuildingOperations] - default implementation.

## TreeBuildingOperations

An object containing information on how to manipulate the knowledge of other elements.

- Must be inherited from [ISingleEntityOperations][i_singleEntityOperations]
- [SingleEntityOperationsFacade][b_singleEntityOperations] - default implementation.


[i_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/IFact.cs "IFact"
[b_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/FactBase.cs "FactBase"
[i_factType]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/IFactType.cs "IFactType"
[b_factType]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.BaseEntities/FactType.cs "FactType"
[i_factRule]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/IFactRule.cs "IFactRule"
[b_factRule]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.BaseEntities/FactRuleBase.cs "FactRuleBase"
[i_factRuleCollection]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/IFactRuleCollection.cs "IFactRuleCollection"
[b_factRuleCollection]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.BaseEntities/FactRuleCollectionBase.cs "FactRuleCollectionBase"
[i_WantAction]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/IWantAction.cs "IWantAction"
[b_WantAction]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.BaseEntities/WantActionBase.cs "WantActionBase"
[i_treeBuildingOperations]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/Operations/ITreeBuildingOperations.cs "TreeBuildingOperations"
[b_treeBuildingOperations]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Facades/TreeBuildingOperations/TreeBuildingOperationsFacade.cs "TreeBuildingOperationsFacade"
[i_singleEntityOperations]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/Operations/ISingleEntityOperations.cs "SingleEntityOperations"
[b_singleEntityOperations]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Facades/SingleEntityOperations/SingleEntityOperationsFacade.cs "SingleEntityOperationsFacade"
