# Day 09 — Postman Basics and Testing GET, POST, PUT, and DELETE

## 1. What Postman does

Yesterday, you opened a link and your browser asked for a sample post. Today, you choose what to ask for and what data to send. **Postman** is a tool that lets you send that request directly to the API and inspect the reply. [Postman request guide](https://learning.postman.com/docs/use/send-requests/requests/)

Think of a shop's notice board. You can read a notice with **GET**, add a new one with **POST**, replace an existing notice with **PUT**, or ask to remove it with **DELETE**.

## 2. What to fill in and what to check

| In Postman | What it means |
| --- | --- |
| **Method** | The action you want, such as `GET`. |
| **URL** | The address you send the request to. The `/1` in `/posts/1` identifies post 1. |
| **Headers** | Extra information about the request. `Content-Type: application/json` tells the server you are sending JSON. |
| **Request body** | The data you send, such as the title and text of a new post. |
| **Response status and body** | The status tells you how the request went. The response body holds any data the server sent back. |

Check the status code and the contents of the reply. For example, a successful status with the wrong title is a mismatch if the reply should contain the title you sent. [Postman request body guide](https://learning.postman.com/docs/use/send-requests/create-requests/parameters)

## 3. Hands-on practice with JSONPlaceholder

Use Postman or its free browser client. JSONPlaceholder provides sample posts and requires no API key. In the Postman app, create an HTTP request, choose the method beside the URL field, and select **Send** when ready. For requests that send JSON, use **Body → raw → JSON**. In the browser client, enter JSON in the body editor and use **Headers** to set `Content-Type` to `application/json`. [Free Postman browser client](https://www.postman.com/tools/rest-api-client) · [JSONPlaceholder guide](https://jsonplaceholder.typicode.com/guide/)

1. **Read a post.** Choose **GET** and use `https://jsonplaceholder.typicode.com/posts/1`. Leave the request body empty. Expect `200 OK` and check that the reply has `"id": 1`. Write down the original title.
2. **Create a sample post.** Choose **POST** and use `https://jsonplaceholder.typicode.com/posts`. Send the JSON below. Expect `201 Created` and check that the reply includes your title and a new ID, typically `101`.

   ```json
   {
     "title": "QA practice",
     "body": "My first Postman request",
     "userId": 1
   }
   ```

3. **Replace an existing sample post.** Choose **PUT** and use `https://jsonplaceholder.typicode.com/posts/1`. Send the JSON below. Expect `200 OK`, ID `1`, and the title `Updated QA practice`.

   ```json
   {
     "id": 1,
     "title": "Updated QA practice",
     "body": "My replacement text",
     "userId": 1
   }
   ```

4. **Try deleting a sample post.** Choose **DELETE** and use `https://jsonplaceholder.typicode.com/posts/1`. Clear the request body. Expect `200 OK` and `{}`, an empty JSON object.
5. **Read post 1 again.** Choose **GET** and use the same URL as in Step 1. Expect `200 OK`, ID `1`, and the original title. JSONPlaceholder simulates the create, replace, and delete replies, so the sample data stays available for practice. [JSONPlaceholder guide](https://jsonplaceholder.typicode.com/guide/)

| Request | Expected result | Actual status and body | Test status |
| --- | --- | --- | --- |
| `GET /posts/1` | `200`, ID `1`, and a title. | Record what you saw. | Pass or Fail |
| `POST /posts` | `201`, the submitted title, and a new ID. | Record what you saw. | Pass or Fail |
| `PUT /posts/1` | `200`, ID `1`, and the replacement title. | Record what you saw. | Pass or Fail |
| `DELETE /posts/1` | `200` and `{}`. | Record what you saw. | Pass or Fail |
| `GET /posts/1` after DELETE | `200`, ID `1`, and the original title. | Record what you saw. | Pass or Fail |
