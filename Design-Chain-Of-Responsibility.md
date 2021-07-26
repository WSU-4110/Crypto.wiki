## Overview

Because a one-to-one mapping does not exist from OOP design patterns to functional programming, careful consideration was made for which design pattern would be relevant for the Crypto term project.

The chain of responsibility design pattern can be described by the following statement:

the chain of responsibility pattern avoids coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. It chains the receiving objects and passes the request along the chain until an object handles it

Because we are not dealing with objects in functional programming, we can consider React components to be the functional representation of an OOP class. The functions within these components are chained together, using the chain of responsibility pattern, to decouple the sender and the receiver used to support the front-end, back-end, and middleware.

## Commit Reference Table

| Location          | Branch Name | Commit URI                                                                                                                                                                                   | Functions |
| ----------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| Front End Project | main        | [https://github.com/WSU-4110/Crypto/commit/f8174b3b487f8b0d03ba2d19378631948fbbf742](https://github.com/WSU-4110/Crypto/commit/f8174b3b487f8b0d03ba2d19378631948fbbf742)                     | `handleSubmit()`,  `postUser()`         |
|                   |
| Back End Project  | main        | [https://github.com/WSU-4110/Crypto-Functions/commit/0bf76c7f021ab5ace074f5681e3b29949c8430e6](https://github.com/WSU-4110/Crypto-Functions/commit/0bf76c7f021ab5ace074f5681e3b29949c8430e6) |    `app.post()`       |

## UML Class Diagram

[[/images/corDiagram.png]]

## Explanation of Benefits

Utilizing the Chain of Responsibility design pattern allows the Crypto project to decouple the sender from the receiver when creating a new user in the User database. By giving more than one function a chance to handle the request, we limit the amount of logic required in each of the three functions utilized in the chain ( `handleSubmit()`, `postUser()`, `app.post()` ). This allows us to create additional HTTP endpoints which can then be leveraged by the upstream functions within the front-end to perform additional actions, such as updating a user in the database or deleting a user in the database.

For example, the `handleSubmit()` function may try to Post a user to the User database. If the user already exists, then the `handleSubmit()` function could call an `updateUser()` function to update an existing User record. In this way, we chain the functions together to perform updates within the User database.

A list of benefits of using the Chain of Responsibility design pattern include:

- Reduced Coupling
- Added flexibility

## Explanation of Consequences

There are minimal consequences of using the Chain of Responsibility design pattern. Perhaps the most important consequence of using this pattern is understating how the functions are chained together to create a record in the User database. 

As a result, refactoring this code may prove time-consuming as the developer will need to modify the logic within each of the three functions across two separate projects, the front-end and the back-end, should they decide to change how a user is created in the User database.

It is worth noting that the consequences of utilizing this design pattern are diminished by using a functional programming style, as we can easily swap one function in the dependency chain with another function.

A list of consequences of using the Chain of Responsibility design pattern include:

- Receipt isn’t guaranteed
  - We address this by configuring our function as a promise, which will send a response back to the front end when a user record is created in the User database
