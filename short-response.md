# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**
A **server** is a computer or program that receives requests and sends back responses. You can think of a server as a **food delivery app**. A **customer** (client) places an **order** (request) for a **specific food item** (endpoint), which is sent to the **restaurant** (server). The restaurant then **sends** (responds) a deliveryman with the requested order. Once the delivery was successful, the app sent a **message** (status code) confirming that the order was delivered, and if anything went wrong, it would send a message.

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**
**Middleware** is a controller function in **Express** that intercepts and processes incoming **HTTP requests**. It can perform **server-side actions** before passing to the middleware; one of its actions is to log **information** of every request that is sent to the server, like
the **endpoint** of the request, the request **method**, and the **time** the request was received, which can be incredibly helpful for **debugging**. Once a middleware has finished its purpose, it can invoke `next()`, which allows the middleware to send control to the next middleware registered to handle the current request

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**
If an **API** is stored on the client side, users can access it through **developer tools**, allowing them to **steal** your request resources. To prevent users from stealing your API, you can use the **Proxy Server Strategy**, which hides your API code within your **backend** code. This means the client must fetch from the frontend to the backend, then to the API, keeping the API hidden. And if you ever want to publish your code on **GitHub**, you'll need to keep your API in a `.env` file, which stores the data you want to keep hidden and acts as a **middleman**.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**
1. I’ll check if the variable they're trying to send a request to even exists, since you can’t use `PATCH` on something that is not **defined**.

2. I’ll debug the PATCH check if an **error** or something is **missing** with the middleware that is causing it not to update data.

3. I’ll check if **Postman** has any info or error to see if they know the problem.
