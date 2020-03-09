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

## How to use the fact factory

How to use a fact factory will be easiest to show with an example.

I must say right away that the example code can be found [here][factory_example].

Let's imagine that we have a movie service. Let's imagine that we have a movie service. In our case, we will work only with 3 databases:

- users DB;

- Movies DB;

- Discounts DB.

Let's get started with an example.

### Project creation

There is nothing special here. You can create any project. I will create a test project for simplicity and give it the name of it [MovieServiceExample][example_project].

After that, we need to add a link to our library. You can add it as a NuGet package or download and compile the code.

### Environment preparation

Now that we have a project, let's create our service in it (of course, not all, but only a small part). The first thing we need to do is add entities users, movies and discounts.

~~~ c#
public class User
{
    public int Id { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }
}

public class Movie
{
    public int Id { get; set; }

    public string Name { get; set; }

    public int Cost { get; set; }
}

public class Discount
{
    public int Id { get; set; }

    public int UserId { get; set; }

    public int MovieId { get; set; }

    public int MovieDiscount { get; set; }
}
~~~

Let's create our database semblance in test class.

~~~ c#
List<User> UserDB;

List<Movie> MovieDB;

List<Discount> DiscountDB;

[TestInitialize]
public void Initialize()
{
    UserDB = new List<User>
    {
        new User { Id = 1, Email = "john_cornero@example.com", Name = "John Cornero"},
        new User { Id = 2, Email = "liza_famez@example.com", Name = "Liza Famez"},
        new User { Id = 3, Email = "judy_gonzalez@example.com", Name = "Judy Gonzalez"},
    };

    MovieDB = new List<Movie>
    {
        new Movie { Id = 1, Name = "My Hero Academia: Heroes Rising", Cost = 11, },
        new Movie { Id = 2, Name = "Bad Boys for Life", Cost = 12, },
        new Movie { Id = 3, Name = "Bloodshot", Cost = 13, },
    };

    DiscountDB = new List<Discount>
    {
        new Discount { Id = 1, MovieDiscount = 5, MovieId = 1, UserId = 3 },
        new Discount { Id = 2, MovieDiscount = 4, MovieId = 2, UserId = 2 },
        new Discount { Id = 3, MovieDiscount = 3, MovieId = 3, UserId = 1 },
    };
}
~~~

Excellent. Our databases are ready. Now let's move on to preparing the fact factory itself. As an implementation, let's take the [default factory][factory], which is already in the library. The first thing we need to do is create the facts that we need. In the [default factory][factory], they should all inherit from the [base class][b_fact] defined in the library. For ease of perception, I will add the word fact to the classes describing the fact.

~~~ c#
/// <summary>
/// Fact stores user information
/// </summary>
public class UserFact : FactBase<User>
{
    public UserFact(User value) : base(value)
    {
    }
}

/// <summary>
/// Fact stores user email information
/// </summary>
public class UserEmailFact : FactBase<string>
{
    public UserEmailFact(string value) : base(value)
    {
    }
}

/// <summary>
/// The fact stores information about the size of the discount
/// </summary>
public class MovieDiscountFact : FactBase<int>
{
    public MovieDiscountFact(int value) : base(value)
    {
    }
}

/// <summary>
/// Fact stores movie id information
/// </summary>
public class MovieIdFact : FactBase<int>
{
    public MovieIdFact(int value) : base(value)
    {
    }
}

/// <summary>
/// The fact stores information about the movie
/// </summary>
public class MovieFact : FactBase<Movie>
{
    public MovieFact(Movie value) : base(value)
    {
    }
}

/// <summary>
/// The fact stores information about the cost of buying a movie for the user
/// </summary>
public class MoviePurchasePriceFact : FactBase<int>
{
    public MoviePurchasePriceFact(int value) : base(value)
    {
    }
}
~~~

Now that we have the facts, we need to write calculation rules for them.

~~~ c#
FactRuleCollection Rules;

[TestInitialize]
public void Initialize()
{
    //... previous code

    Rules = new FactRuleCollection
    {
        // If we have a user, then we can find out his email.
        (UserFact fact) => new UserEmailFact(fact.Value.Email),

        // If we have an email, then we can recognize the user.
        (UserEmailFact fact) => new UserFact(UserDB.Single(user => user.Email == fact.Value)),

        // If we have a movie ID, you can find a movie.
        (MovieIdFact fact) => new MovieFact(MovieDB.Single(movie => movie.Id == fact.Value)),

        // If we have a movie, you can find a movie ID.
        (MovieFact fact) => new MovieIdFact(fact.Value.Id),

        // If we have a user and a movie, then we can add a user discount amount.
        (UserFact userFact, MovieFact movieFact) =>
        {
            int result = 0;

            var dicounts = DiscountDB.Where(dicount => dicount.UserId == userFact.Value.Id && dicount.MovieId == movieFact.Value.Id).ToList();

            if (dicounts != null)
            {
                foreach(var dicount in dicounts)
                {
                    result += dicount.MovieDiscount;
                }

                if (result > movieFact.Value.Cost)
                    result = movieFact.Value.Cost;
            }

            return new MovieDiscountFact(result);
        },

        // If we have a movie and a discount size, then we can calculate the cost of the movie.
        (MovieFact movieFact, MovieDiscountFact movieDiscountFact) => new MoviePurchasePriceFact(movieFact.Value.Cost - movieDiscountFact.Value),
    };
}
~~~

Not much left :) Now we can safely create our fact factory.

~~~ c#
FactFactory Factory;

[TestInitialize]
public void Initialize()
{
    //... previous code

    Factory = new FactFactory();
    Factory.Rules.AddRange(Rules);
}
~~~

### Using the fact factory

We finally created our fact factory. So let's use it.

~~~ c#
[TestMethod]
[Description("Calculate the cost of a 'My Hero Academia: Heroes Rising' movie for a 'Judy Gonzalez' user")]
public void CalculatingCcostBuyingMovie_1()
{
    // We have information about the user's mail and the identifier of the film, what he wants to buy.
    string email = "judy_gonzalez@example.com";
    int movieId = 1;

    // Let's tell the factory what we know
    Factory.Container.Add(new UserEmailFact(email));
    Factory.Container.Add(new MovieIdFact(movieId));

    // We ask the factory to calculate the cost of buying a movie for our user.
    int price = Factory.DeriveFact<MoviePurchasePriceFact>().Value;

    // If we look at the database, we will see that for this user the discount on the purchase of this film is 5. The movie itself costs 11.
    Assert.AreEqual(6, price, "We expected a different purchase price.");
}

[TestMethod]
[Description("Calculate the cost of a 'My Hero Academia: Heroes Rising' movie for a 'John Cornero' user")]
public void CalculatingCcostBuyingMovie_2()
{
    // We have information about the user's mail and the identifier of the film, what he wants to buy.
    string email = "john_cornero@example.com";
    int movieId = 1;

    // Let's tell the factory what we know
    Factory.Container.Add(new UserEmailFact(email));
    Factory.Container.Add(new MovieIdFact(movieId));

    // We ask the factory to calculate the cost of buying a movie for our user.
    int price = Factory.DeriveFact<MoviePurchasePriceFact>().Value;

    // For this user, the discount for this movie is not configured. Therefore we expect full value.
    Assert.AreEqual(MovieDB.Single(m => m.Id == movieId).Cost, price, "We expected a different purchase price.");
}
~~~

### Special facts

Let's tell you about special facts.

**NotContained**. Using this fact, you say: "The fact should not be contained in the container at the time of derive". Its use can be seen [here][not_contained_tests].

**Contained**. Using this fact, you say: "The fact should be contained in the container at the time of derive". Its use can be seen [here][contained_tests].

**NoDerived**. Using this fact, you say: “Fact cannot be calculated on the basis of available information”. Its use can be seen [here][no_derived_tests].

[i_factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Interfaces/IFactFactory.cs "IFactFactory"
[i_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Interfaces/IFact.cs "IFact"
[b_factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/FactFactoryBase.cs "FactFactoryBase"
[b_container]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Entities/FactContainerBase.cs "FactContainerBase"
[b_rule]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Entities/FactRuleBase.cs "FactRuleBase"
[b_rules]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Entities/FactRuleCollectionBase.cs "FactRuleCollectionBase"
[error_factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Exceptions/FactFactoryException.cs "FactFactoryException"
[error_derive_factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Exceptions/InvalidDeriveOperationException.cs "InvalidDeriveOperationException"
[example_project]: https://github.com/GetcuReone/FactFactory/tree/master/FactFactory/MovieServiceExample "MovieServiceExample"
[factory]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/FactFactory.cs "FactFactory"
[b_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/Facts/FactBase.cs "FactBase"
[factory_example]: https://github.com/GetcuReone/FactFactory/tree/master/FactFactory/MovieServiceExample "MovieServiceExample"
[not_contained_tests]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactoryTests/FactFactoryT/NotContainedTests.cs "NotContainedTests"
[no_derived_tests]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactoryTests/FactFactoryT/NoDerivedTests.cs "NoDerivedTests"
[contained_tests]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactoryTests/FactFactoryT/ContainedTests.cs "ContainedTests"
