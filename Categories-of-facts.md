# Categories of facts

## Just facts

The most common facts you use. Needed to store basic information.

- Must be inherited from [IFact][i_fact]
- [FactBase][b_fact] - default implementation.

## Special facts

Facts that carry some additional information that is not directly related to the main one. For example, the time of the request for facts.
The most common use of them is to extend the functionality of the library. And their peculiarity is that they cannot be calculated by the rule. They need to be placed in a container without using the rules.

- Must be inherited from [ISpecialFact][i_specialFact]
- [SpecialFactBase][b_specialFact] - default implementation.

## BuildCondition facts

Quite an interesting category of facts. 

- This category of facts cannot be added to the container yourself
- After calculating all the facts you requested, you also will not find these facts in the container
- These facts exist only during the execution of your request

This category of facts determines the possibility of executing one or another instruction when constructing a decision tree in accordance with a condition.
For example, the following facts now come with the factory:

- [*BuildContained*][build_contained_fact] - A command with such a fact can be run only if the fact, the type of which is specified as generic, is contained in the container when the decision tree was built.
- [*BuildNotContained*][build_notContained_fact] - A command with such a fact can be run only if the fact, the type of which is specified as generic, is not contained in the container when the decision tree was built.
- [*BuildCanDerived*][build_canDerived_fact] - A command with such a fact can be run only if the fact, the type of which is specified as universal, can be calculated and output with the current set of facts when the decision tree was built.
- [*BuildCannotDerived*][build_cannotDerived_fact] - A command with such a fact can be run only if the fact, the type of which is specified as universal, cannot be calculated and output with the current set of facts when the decision tree was built.

Also:

- Must be inherited from [IBuildConditionFact][i_build_conditionFact]
- [BuildConditionFactBase][base_build_conditionFact] - default implementation.

[i_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/IFact.cs "IFact"
[b_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/FactBase.cs "FactBase"
[i_specialFact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/SpecialFacts/ISpecialFact.cs "ISpecialFact"
[b_specialFact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/SpecialFactBase.cs "SpecialFactBase"

[build_contained_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/BuildCondition/BuildContained.cs "BuildContained"
[build_notContained_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/BuildCondition/BuildNotContained.cs "BuildNotContained"
[build_canDerived_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/BuildCondition/BuildCanDerived.cs "BuildCanDerived"
[build_cannotDerived_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/BuildCondition/BuildCannotDerived.cs "BuildCannotDerived"
[i_build_conditionFact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/SpecialFacts/IBuildConditionFact.cs "IBuildConditionFact"
[base_build_conditionFact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/BuildCondition/BuildConditionFactBase.cs "ConditionFactBase"
