If you have any experience with express, it should look very similar.

## Request Parameters

You can create url schemes, to represent most of the common use-cases. 

`/user/:userId/book/:bookId` allows you to create a nested parameterised resource url.

You can find the parameters in `req.params`, for example `req.params.userId` will give you the userId.

`/greet?message="Hello World"` represents url with query parameters, which you can get in `req.query` object, so to get the message, you can do `req.query.message`.

If you are create resource urls for post data, you can access that using `req.body`, for example sending some payload like
```js
{
  id: 2,
  content: "Hello"
}
```
you can use `req.body.id` and `req.body.content` to access the payload values.

All values will be `String` 😛, if you don't know yet!










