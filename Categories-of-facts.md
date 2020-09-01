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

## Condition facts

Quite an interesting category of facts. 

- This category of facts cannot be added to the container yourself
- After calculating all the facts you requested, you also will not find these facts in the container
- These facts exist only during the execution of your request

This category of facts determines whether it is possible to execute a specific instruction in accordance with a condition.
For example, now the following facts are supplied with the factory:

- [*Contained*][contained_fact] - A command with such a fact can be run only if the fact, the type of which is specified as generic, is contained in the container.
- [*NotContained*][notContained_fact] - A command with such a fact can be run only if the fact, the type of which is specified as generic, is not contained in the container.
- [*CanDerived*][canDerived_fact] - A command with such a fact can be run only if the fact, the type of which is specified as universal, can be calculated and output with the current set of facts.
- [*CannotDerived*][cannotDerived_fact] - A command with such a fact can be run only if the fact, the type of which is specified as universal, cannot be calculated and output with the current set of facts.

Also:

- Must be inherited from [IConditionFact][i_conditionFact]
- [ConditionFactBase][b_conditionFact] - default implementation.

[i_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/IFact.cs "IFact"
[b_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/FactBase.cs "FactBase"
[i_specialFact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/SpecialFacts/ISpecialFact.cs "ISpecialFact"
[b_specialFact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/SpecialFactBase.cs "SpecialFactBase"
[contained_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/Contained.cs "Contained"
[notContained_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/NotContained.cs "NotContained"
[canDerived_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/CanDerived.cs "CanDerived"
[cannotDerived_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/CannotDerived.cs "CannotDerived"
[i_conditionFact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory.Interfaces/SpecialFacts/IConditionFact.cs "IConditionFact"
[b_conditionFact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/SpecialFacts/ConditionFactBase.cs "ConditionFactBase"
