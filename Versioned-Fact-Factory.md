# Versioned fact factory

A [fact factory][versioned_factory_base] with a version is a fact factory whose functionality has been extended to work with versions.
It is important to understand that this is not a decision not to change the logic of the base fact factory. This imposes additional restrictions on this logic, so you can work with it in the same way as with the [original factory[factory_base]]. You can also simply install versions as a bonus.

## Why is this done

To understand why a fact factory is created using version control, you need to understand why a [fact factory][factory_wiki] is used.

When creating the versioned fact factory, I had two goals.

### Simplify the re-testing process

Let's imagine the following situation. We have some kind of product in which we actively use the fact factory tool. We use it and we really like it. This is convenient when you once figured out what and how to calculate, wrote a new rule for the factory, and then it just uses this rule every time. And at this pace we have accumulated dozens of rules.

But no luck, now we need to change the logic of computing one of the rules. If you care about the quality of your product, you should re-test all product components that use this rule. This is where the problems arise. In this situation, one big problem may arise, namely the cost of retesting. And if you're out of luck, then re-testing the product will cost you big financial losses.

Here I propose as a solution to introduce a fact factory with version control. Wow! What if you do not need to change the existing rule, but just write the same thing, but with a larger version? In this case, you can continue to use the old version in those components of the product where the old rule was completely appropriate. And use a higher version, only where necessary.

### Extended functionality

The original version of the fact factory was fully operational. However, she had a big problem. She could not expand the functionality. To implement version control in the original factory, I would have to redo the main functionality. I started this project to make the fact factory setup process more convenient and give an example of how to extend the basic functionality.

## How it works

Working with a fact factory with version control is practically no different from working with a [regular factory][factory_wiki].

### Versioned Interfaces

The main innovation in the versioned fact factory is the interfaces [IFactTypeVersionInfo][type_version_info], [IVersionFact][version_fact], [IVersionedFact][versioned_fact] and [IVersionedFactRule][versioned_rule].
Thanks to these interfaces, version selection logic is implemented.

**IFactTypeVersionInfo** obliges to contain information about the type of fact whose value is the version.

**IVersionFact** interface for facts whose values are version. He oblige to implement *IsLessThan*, *IsMoreThan* and *EqualVersion* methods on this fact. These methods are used to compare versions.

**IVersionedFact** This is the basic interface for all the facts that the [fact factory with versions][versioned_factory_base] works with. It forces you to define a property that stores version information about a fact.

**IVersionedFactRule** this is the interface for the versioned rule. it obliges you to implement a method that can determine if two rules are the same, only with different versions.

### Work logic

The basic logic of actions has not changed, but has been adjusted.
Now when creating rules or querying facts, you can also indicate their versions.

### What happens in the Derive method

1. The method takes all the facts that you requested through the *WantFact* method;

2. We select the rules for calculation according to the following principle: “From all versions of the rule, exclude everything older than the requested version, and take the rule with the maximum version from the remaining ones”;

3. In the list of rules we look for those that are able to calculate the facts we need;

4. We do the same for the facts that are necessary for the rules found;

5. We repeat this procedure until we get to the facts that are in the container. Thus building the rule tree;

6. We verify that all the facts we requested can be calculated;

7. We calculete facts;

8. We return the requested facts to you.

**Important notes**:

1. Not specifying the version of the rules is the same as saying “*this is the maximum possible version of the rule*”.

2. If the fact was in the container before the start of the method call, then its version is not taken into account and the fact is considered suitable for any rule.

These notes can also be customized as desired.

## How to use the versioned fact factory

An example can be found [here][versioned_example_project].

As a basis, we take the same [example][example_project] that was considered with an [ordinary factory of facts][factory_wiki].
Just change a couple of details in it.

### Change base class for facts

Change the base class from [regular][fact_base] to [version][versioned_fact_base].

~~~ c#
/// <summary>
/// The fact stores information about the size of the discount
/// </summary>
public class MovieDiscountFact : VersionedFactBase<int>
{
    public MovieDiscountFact(int value) : base(value)
    {
    }
}

/// <summary>
/// The fact stores information about the movie
/// </summary>
public class MovieFact : VersionedFactBase<Movie>
{
    public MovieFact(Movie value) : base(value)
    {
    }
}

/// <summary>
/// Fact stores movie id information
/// </summary>
public class MovieIdFact : VersionedFactBase<int>
{
    public MovieIdFact(int value) : base(value)
    {
    }
}

/// <summary>
/// The fact stores information about the cost of buying a movie for the user
/// </summary>
public class MoviePurchasePriceFact : VersionedFactBase<int>
{
    public MoviePurchasePriceFact(int value) : base(value)
    {
    }
}

/// <summary>
/// Fact stores user email information
/// </summary>
public class UserEmailFact : VersionedFactBase<string>
{
    public UserEmailFact(string value) : base(value)
    {
    }
}

/// <summary>
/// Fact stores user information
/// </summary>
public class UserFact : VersionedFactBase<User>
{
    public UserFact(User value) : base(value)
    {
    }
}
~~~

### Add facts with versions

The library is set up so that you yourself can implement the facts with the versions as you like. But for convenience, the library already has a [set of default base classes][versioned_versions] for such facts:

- **DateTimeVersionBase** base class for *DateTim* type-based versions;

- **IntVersionBase** base class for *int* type-based versions;

- **LongVersionBase** base class for *long* type-based versions;

- **UintVersionBase** base class for *uint* type-based versions;

- **UlongVersionBase** base class for *ulong* type-based versions;

In our example, we will take the date and time as the basis. Let's create two versions.

~~~ c#
public sealed class Version2019 : DateTimeVersionBase
{
    public Version2019() : base(new DateTime(2019, 1, 1))
    {
    }
}

public sealed class Version2020 : DateTimeVersionBase
{
    public Version2020() : base(new DateTime(2020, 1, 1))
    {
    }
}
~~~

### Set up our version control environment

~~~ c#
List<User> UserDB;

List<Movie> MovieDB;

List<Discount> DiscountDB;

VersionedFactRuleCollection Rules;

VersionedFactFactory Factory;

/// <summary>
/// The method returns instances of all versions used in the rules.
/// </summary>
/// <returns></returns>
private List<IVersionFact> GetAllVersion()
{
    return new List<IVersionFact>
    {
        new Version2019(),
        new Version2020(),
    };
}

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

    Rules = new VersionedFactRuleCollection
    {
        // If we have a user, then we can find out his email.
        (Version2019 _, UserFact fact) => new UserEmailFact(fact.Value.Email),

        // If we have an email, then we can recognize the user.
        (Version2019 _, UserEmailFact fact) => new UserFact(UserDB.Single(user => user.Email == fact.Value)),

        // If we have a movie ID, you can find a movie.
        (Version2019 _, MovieIdFact fact) => new MovieFact(MovieDB.Single(movie => movie.Id == fact.Value)),

        // If we have a movie, you can find a movie ID.
        (Version2019 _, MovieFact fact) => new MovieIdFact(fact.Value.Id),

        // If we have a user and a movie, then we can add a user discount amount.
        (Version2019 _, UserFact userFact, MovieFact movieFact) =>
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
        (Version2019 _, MovieFact movieFact, MovieDiscountFact movieDiscountFact) => new MoviePurchasePriceFact(movieFact.Value.Cost - movieDiscountFact.Value),
    };

    Factory = new VersionedFactFactory(GetAllVersion);
    Factory.Rules.AddRange(Rules);
}
~~~

### Change example

In our tests, we explicitly indicate the requested version.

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
    int price = Factory.DeriveFact<MoviePurchasePriceFact, Version2019>().Value;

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
    int price = Factory.DeriveFact<MoviePurchasePriceFact, Version2019>().Value;

    // For this user, the discount for this movie is not configured. Therefore we expect full value.
    Assert.AreEqual(MovieDB.Single(m => m.Id == movieId).Cost, price, "We expected a different purchase price.");
}
~~~

### Let's demonstrate the versioned approach

Let's imagine that our discounts have a new property *Enabled*.

~~~ c#
public class Discount
    {
        public int Id { get; set; }

        public int UserId { get; set; }

        public int MovieId { get; set; }

        public int MovieDiscount { get; set; }

        public bool Enabled { get; set; } = true;
    }
~~~

And in some, but not all parts of our system, this new property should be taken into account when calculating discounts.
To solve this problem, we can simply add a new version of the discount calculation rule.

~~~ c#
(Version2020 _, UserFact userFact, MovieFact movieFact) =>
{
    int result = 0;

    var dicounts = DiscountDB.Where(dicount => dicount.UserId == userFact.Value.Id && dicount.MovieId == movieFact.Value.Id).ToList();

    if (dicounts != null)
    {
        foreach(var dicount in dicounts)
        {
            if (dicount.Enabled)
                result += dicount.MovieDiscount;
        }

        if (result > movieFact.Value.Cost)
            result = movieFact.Value.Cost;
    }

    return new MovieDiscountFact(result);
},
~~~

Change information for one of the discounts.

~~~ c#
DiscountDB = new List<Discount>
{
    new Discount { Id = 1, MovieDiscount = 5, MovieId = 1, UserId = 3, Enabled = false, },
    new Discount { Id = 2, MovieDiscount = 4, MovieId = 2, UserId = 2 },
    new Discount { Id = 3, MovieDiscount = 3, MovieId = 3, UserId = 1 },
};
~~~

Let's create our new test.

~~~ c#
[TestMethod]
[Description("Calculate the cost of the movie 'My Hero's Academy: Rise of the Heroes' for the user 'Judy Gonzalez' according to the new rule")]
public void CalculatingCcostBuyingMovie_3()
{
    // We have information about the user's mail and the identifier of the film, what he wants to buy.
    string email = "judy_gonzalez@example.com";
    int movieId = 1;

    // Let's tell the factory what we know
    Factory.Container.Add(new UserEmailFact(email));
    Factory.Container.Add(new MovieIdFact(movieId));

    // We ask the factory to calculate the cost of buying a movie for our user.
    int price = Factory.DeriveFact<MoviePurchasePriceFact, Version2020>().Value;

    // Calculate the cost of the movie "My Hero's Academy: Rise of the Heroes" for the user "Judy Gonzalez" according to the new rule.
    Assert.AreEqual(MovieDB.First(movie => movie.Id == movieId).Cost, price, "We expected a different purchase price.");
}
~~~

[versioned_factory_base]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/VersionedFactFactory/FactFactory.Versioned/VersionedFactFactoryBase.cs "VersionedFactFactoryBase"
[factory_base]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/FactFactory/FactFactoryBase.cs "FactFactoryBase"
[factory_wiki]: Fact-Factory.md "Fact Factory"
[type_version_info]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/VersionedFactFactory/FactFactory.Versioned/Interfaces/IFactTypeVersionInfo.cs "IFactTypeVersionInfo"
[version_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/VersionedFactFactory/FactFactory.Versioned/Interfaces/IVersionFact.cs "IVersionFact"
[versioned_fact]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/VersionedFactFactory/FactFactory.Versioned/Interfaces/IVersionedFact.cs "IVersionedFact"
[versioned_rule]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/VersionedFactFactory/FactFactory.Versioned/Interfaces/IVersionedFactRule.cs "IVersionedFactRule"
[example_project]: https://github.com/GetcuReone/FactFactory/tree/master/FactFactory/DefaultFactFactory/MovieServiceExample "MovieServiceExample"
[fact_base]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/DefaultFactFactory/FactFactory.Default/FactFactory.cs "FactBase"
[versioned_fact_base]: https://github.com/GetcuReone/FactFactory/blob/master/FactFactory/VersionedFactFactory/FactFactory.Versioned/VersionedFactBase.cs "VersionedFactBase"
[versioned_versions]: https://github.com/GetcuReone/FactFactory/tree/master/FactFactory/VersionedFactFactory/FactFactory.Versioned/Versions "Versions"
[versioned_example_project]: https://github.com/GetcuReone/FactFactory/tree/master/FactFactory/VersionedFactFactory/Versioned_MovieServiceExample "MovieServiceExample"
