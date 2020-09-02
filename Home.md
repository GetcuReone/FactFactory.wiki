# Welcome to the FactFactory wiki

Welcome to my Factory of Facts project. In this project, I realized my vision of a fact factory.
The essence of this project comes down to the implementation of a tool that can do the following:

- remember how to calculate a fact;
- calculate and return the fact you are asking for based on the knowledge from the previous skill.

## General work algorithm

1. You fill the container with the facts you have;
2. You demand the facts that you need;
3. We define a set of rules to compute the facts you need;
4. We calculate and give you the facts you requested.

### Priority of rules

If we are faced with a situation where several rules are able to calculate a fact, then we prioritize as follows:

- The rule that requires the most facts from the "condition facts" category;
- The rule that requires the most facts from the "special facts" category;
- The rule that requires the least number of facts to enter;
- First rule in the collection of rules.

## Related

- [Basic elements][basic_elemetns]
- [Categories of facts][categories_of_facts]
- [How to use it?][usage]
- [Error processing][error_processing]
- [Priority fact factory][priority_page]
- [Versioned fact factory][versioned_page]

[usage]: https://github.com/GetcuReone/FactFactory/wiki/Usage "Usage"
[basic_elemetns]: https://github.com/GetcuReone/FactFactory/wiki/Basic-elements "Basic elements"
[categories_of_facts]: https://github.com/GetcuReone/FactFactory/wiki/Categories-of-facts "Categories of facts"
[error_processing]: https://github.com/GetcuReone/FactFactory/wiki/Error-processing "Error processing"
[priority_page]: https://github.com/GetcuReone/FactFactory/wiki/Priority-fact-factory "Priority fact factory"
[versioned_page]: https://github.com/GetcuReone/FactFactory/wiki/Versioned-fact-factory "Versioned fact factory"
