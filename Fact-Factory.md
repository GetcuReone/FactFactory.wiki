# Fact factory

In the framework of the current project, a fact factory is a machine that can receive other facts based on certain facts.

## How does it work

### **Interface**

Before moving on to implementation, I defined a fact factory [interface][i_factory].
This interface describes the main features of the fact factory.

- **Container** is a repository of facts. The fact factory will work with the facts in this container;

- The **Rules** property contains a list of all the rules that the factory will work with;

- **Derive** is a key factory method. It is he who will deduce the facts from the facts. **DeriveFact** method outputs a specific fact;

- **WantFact** is a method by which you can ask for the facts you need.

### Work logic

The logic of the factory is defined in the base [class][b_factory]. The basic logic of work is reduced to the following actions:

1. You define a list of rules (property *Rules*);

2. You fill the container of facts with the facts that you know (property *Container*);

3. You are asking for the facts you need (method *WantFact*);

4. You tell the factory to calculate and deduce the facts you requested (method *Derive*).

### What happens in the Derive method

1. The method takes all the facts that you requested through the *WantFact* method;

2. In the list of rules we look for those that are able to calculate the facts we need;

3. We do the same for the facts that are necessary for the rules found;

4. We repeat this procedure until we get to the facts that are in the container. Thus building the rule tree;

5. We verify that all the facts we requested can be calculated;

6. We calculete facts;

7. We return the requested facts to you.

### Fact factory limitations

The factory base [class][b_factory] has several limitations.

**Fact** limit. All the facts that the factory works with should be inherited from the class that implements the [fact interface][i_fact]. The interface requires the implementation of a method that returns information about the type of fact.

**Container** limit. The container must inherit from the [base class][b_container] of the container. The limitations of this class do not allow storing more than one fact of the same type in a container.

**Rule** limit. All the rules that the factory works with should be inherited from the [base class][b_rule] of the rule. Limitations of the rule oblige you:

- Do not create rules that do not return a fact;

- Do not create rules that return a fact that arrives at the input of the rule.

**Rules** limit. The *Rules* property must inherit from the [base class][b_rules] of the rule collection. Limiting the rule collection does not allow you to store rules with the same input and output parameters.

### What are the exceptions

Everything is pretty simple here. The factory has only 4 exceptions.

**ArgumentNullException**. Occurs if you did not pass important parameters.

**ArgumentException**. Occurs if the parameters you passed are invalid.

**[FactFactoryException][error_factory]**. This occurs if your actions are not possible in terms of the limitations of the fact factory. Such errors help to detect actions that will lead to malfunctions of the factory before calling the *Derive* method

**[InvalidDeriveOperationException][error_derive_factory]**. The error was created specifically for the *Derive* method. It contains detailed information about the error that occurs when the method works.

[i_factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Interfaces/IFactFactory.cs "IFactFactory"
[i_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Interfaces/IFact.cs "IFact"
[b_factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/FactFactoryBase.cs "FactFactoryBase"
[b_container]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Entities/FactContainerBase.cs "FactContainerBase"
[b_rule]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Entities/FactRuleBase.cs "FactRuleBase"
[b_rules]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Entities/FactRuleCollectionBase.cs "FactRuleCollectionBase"
[error_factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Exceptions/FactFactoryException.cs "FactFactoryException"
[error_derive_factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Exceptions/InvalidDeriveOperationException.cs "InvalidDeriveOperationException"
