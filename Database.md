*Powered by [draw.io](draw.io)*

# Resources

- [Generate UUID values](https://www.uuidgenerator.net/version4)
- [Explains how to form associations using `Sequelize`](https://stackoverflow.com/questions/60190182/sequelize-hasmany-and-belongsto-issue)
- [Explains how to include relations in `Sequelize` query](https://stackoverflow.com/questions/49613328/sequelize-how-to-reverse-query-in-hasmany)

# Diagram

![Untitled Diagram drawio (2)](https://user-images.githubusercontent.com/15867030/200641037-77845738-2ea3-4466-b9ec-5954fc76287c.png)

# Models

## Budget Limit

- category: `String`
  - This type is a simple string that the user provides.
- budget: `Budget`
  - This references back to the budget in which this type is contained
- goal: `Goal`
  - References to the goal type. This is what determines budget limit progress
- user: `User`
  - This is the user who created this limit

## Budget

- date: `Date`
  - When the budget was created
- name: `String`
  - The budget's name
- limits: `Array<BudgetLimit>`
  - All of the limits associated with this budget
- sources: `Array<Source>`
  - All of the sources associated with this budget
- users: `Array<User>`
  - All of the users that have access to this budget

## User

- deviceId: `String`
  - The id used for push notifications
- username: `String`
  - The user's username
- budgets: `Array<Budget>`
  - All of the budgets that this user has access to

## Goal

- amount: `Double`
  - What the actual numerical goal is
- date: `Date`
  - When the goal was created
- name: `String`
  - The name of the goal
- limit: `BudgetLimit`
  - The limit that this goal is associated with
- user: `User`
  - The user that made this goal