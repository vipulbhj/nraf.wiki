# Introduction

NRAF is an abbreviation for "Not Really A Framework", why??, because it's quirky and if not anything else, it's a great conversation starter.

The motivation behind the creation of NRAF was libraries using too many dependencies, which can lead to a wide variety of problems, ranging from maintenance to security, but can't deny the fact, that I just had a itch and wanted to see, how much could I implement from scratch.

The good thing about using `NRAF` is, you will only be downloading one thing, that is `NRAF` and packages made under it. So, all the code you get is written by me, no external dependencies 😝.

# What can you do with it ?

NRAF in its current state, is able to create REST endpoints, do all shorts of shenanigans with them, and also had its own template engine which is built from scratch which allows you to build dynamic website, server static content, etc.

The examples directory at the root of the project contains a variety of example, built using `NRAF`, which can be used for reference.

# Usage

If you have any experience with express, it should look very similar.

## Request Parameters

You can create url schemes, to represent most of the common use-cases. 

`/user/:userId/book/:bookId` allows you to create a nested parameterised resource url.

You can find the parameters in `req.params`, for example `req.params.userId` will give you the userId.

`/greet?message="Hello World"` represents url with query parameters, which you can get in `req.query` object, so to get the message, you can do `req.query.message`.

If you are create resource urls for post data, you can access that using `req.body`, for example sending some payload like
```json
{
  id: 2,
  content: "Hello"
}
```
you can use `req.body.id` and `req.body.content` to access the payload values.

All values will be `String` 😛, if you don't know yet!










