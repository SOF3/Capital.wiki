There is no monetary unit. Why do you need it anyway?

## I want to use it in the display message
Let the user configure the message. Users may not always want to use the same unit all the time, especially for different accounts. The user can type the unit directly in the message, instead of going through the complex process of associating a unit with an account. In fact, this doesn't make sense if you try to sum up multiple accounts with different units.

In fact, most common usages of Capital API involve summing up multiple accounts. Please, give our users the freedom to choose their own unit in every message, instead of forcing the same unit everywhere.

## But I need to implement the `getMonetaryUnit` method in my `EconomyProvider` interface.
Then delete it from the interface. Simple.

## But that breaks BC of my virion!
Then tell your users to update their code. Stop restricting users' freedom from using different units in different messages.