# Day 08 — How the Web and APIs Work

## 1. From clicking a product to seeing its details

When you open a product page, your browser asks a program on another computer for information. The program sends back a reply, and the browser uses what it receives to show the page.

- The **client** sends the request. Your browser is one example.
- The **server** receives the request and sends a **response**, which is the reply.
- **HTTP** stands for **Hypertext Transfer Protocol**. It is the set of rules the client and server use to send requests and replies. **HTTPS** uses an encrypted connection to protect that exchange.
- A **web API**, short for **Application Programming Interface**, gives programs a defined way to ask for data or request an action over the web. An **endpoint** is an address where an API accepts requests. A product endpoint might end in `/products/42`.

## 2. Say what you want the server to do

An HTTP **method** tells the server what kind of action you are asking for.

| Method | Meaning | Shopping example |
| --- | --- | --- |
| `GET` | Read data. | Get the details for a backpack. |
| `POST` | Submit data, often to create something. | Place a new order. |
| `PUT` | Replace the data at an address. | Replace a saved delivery address. |
| `PATCH` | Update part of the data. | Change the postal code in a saved address. |
| `DELETE` | Ask to remove something. | Remove a saved address. |

[MDN HTTP methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)

## 3. Read the response

The **status code** is a number that tells you how the request went. The **response body** holds any data the server sends back, such as product details or an error message.

| Status | What it means in everyday English |
| --- | --- |
| `200 OK` | The request succeeded. |
| `201 Created` | The request succeeded and created something new. |
| `204 No Content` | The request succeeded and the server returned no response body. |
| `400 Bad Request` | The server could not process the request because something about it was invalid. |
| `404 Not Found` | The server could not find what the request asked for. |
| `500 Internal Server Error` | Something unexpected went wrong on the server. |

When testing, compare the status code and any expected response data with what you actually got. [MDN status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

## 4. Read JSON data

**JSON**, short for **JavaScript Object Notation**, is a text format programs use to exchange data. The braces `{}` group information about one thing. Square brackets `[]` hold a list.

```json
{
  "id": 42,
  "name": "Backpack",
  "inStock": true,
  "colors": ["black", "blue"]
}
```

The labels on the left are **keys**. The things beside them are **values**. Here, `id` has the number `42`, `name` has the text `"Backpack"`, `inStock` has a true-or-false value, and `colors` has a list of two text values.

## 5. Hands-on practice with JSONPlaceholder

JSONPlaceholder is a free API with sample data. This exercise uses a browser and requires no account. [JSONPlaceholder guide](https://jsonplaceholder.typicode.com/guide/)

1. Open a Chrome or Edge tab, press **F12**, and select **Network**. Keep this panel open to see the browser's requests.
2. In the same tab, open [sample post 1](https://jsonplaceholder.typicode.com/posts/1). Select the request named `1` in **Network**, then look under **Headers → General** for **Request Method** and **Status Code**. Expect `GET` and `200`. Read the JSON on the page and check that `id` is `1` and `title` contains text.
3. Open [the address for post 99999](https://jsonplaceholder.typicode.com/posts/99999). Select the request named `99999` in **Network** and record its status code. Expect `404` because the API has no post with that ID. Record what the response body shows even if it has no post details.
4. Fill in the actual results below. If your browser shows a failed network request without a status code, record that separately from a response with `404`.

| Request | Expected result | Actual status | Actual body observation |
| --- | --- | --- | --- |
| `GET /posts/1` | `200`, with ID `1` and a title. | Fill in after testing. | Record the ID and whether the title is present. |
| `GET /posts/99999` | `404` and no post details. | Fill in after testing. | Record what you saw. |
