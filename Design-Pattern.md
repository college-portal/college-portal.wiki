The code for this API's endpoints are structured in a design pattern consisting several moving parts, each important to making it work efficiently.

```
Request (Form) => Filters => Controller => Service => Repository => Models => Database
                                   ||
                                 Policy
```

## Request (Form)

Read about [Laravel Requests](https://laravel.com/docs/5.6/requests) which handle GET, PUT, and DELETE actions in this project.

Read about [Laravel Form Requests](https://laravel.com/docs/5.6/validation#creating-form-requests) which handle POST actions in this project. It has the advantage of including authorisation and validation for such requests. 

## Filters

[Laravel Filters](https://github.com/mykeels/laravel-filters) are a construct that help manage data access and transformation with query strings in Laravel applications. Read more about them [here](https://medium.com/@mykeels/writing-clean-composable-eloquent-filters-edd242c82cc8) and [here](https://medium.com/@mykeels/writing-even-better-eloquent-filters-ee23ab24a49c).

This project primarily uses filters to control the structure of data it responds with. 

### For Example (User with Staff)

To retrieve a user's basic profile, you would use the `~/users/:id` endpoint. 

If you wanted to retrieve all staff profiles belonging to that user along with the basic profile, you would use `~/users/:id?with_staff`.

## Controller

Read about [Laravel Controllers](https://laravel.com/docs/5.6/controllers).

## Policy

Read about [Laravel Policies](https://laravel.com/docs/5.6/authorization#creating-policies), an authorisation mechanism we have embraced for its robustness, and ease of use.

## Service

A service is a class that contains business logic used within the application. It has access to Repository classes, and makes use of their functionality to work with the database. 

Authorisation that is not captured by Policy and Form Request classes can be handled within Service classes.  See example here.

## Repository

A repository class handles data access, and typically has 6 methods

| Name	          | Arguments		| Description              |
|---------------|-----------|---------------------------|
| list	| User, Filter |  This returns a collection of data, belonging to a model, that a user has access to, and filtered by the query strings. It may go by other names like the lower-case, plural form of its model name.     |
| single	| $id, Filter	| This returns a single model instance, located by its id, and subject to query string filters. It may go by other names like the lower-case form of its model name |
| delete	| $id | This removes a model instance, located by its id from its table.     |
| create	| Array	| This creates a model instance      |
| update	| $id, Array | This modifies the attributes of an existing model instance, located by its id      |
| count	| Filter	| This returns the number of model instances matching filter queries      |