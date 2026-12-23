# Day 10 — Postman Collections, Environments, and JavaScript Assertions

## 1. Save related requests together

Yesterday, you sent requests to read, create, replace, and delete sample posts. Imagine coming back next week and wanting to repeat those checks. A **collection** is like a folder in Postman where you can save those requests with names such as **Get post 1**. [Postman collections](https://learning.postman.com/docs/use/use-collections/create-collections)

## 2. Give the shared part of the address a name

The post requests share the address `https://jsonplaceholder.typicode.com`. You can store it once under the name `base_url`. A **variable** is a name for a value you want to reuse.

An **environment** is a set of values for where or how you are testing. When **JSONPlaceholder Practice** is selected, Postman replaces `{{base_url}}` in your request with the value you saved there. If your team has two test servers, you could store a different address in each environment and switch between them without editing every request. [Postman environments](https://learning.postman.com/docs/use/send-requests/variables/managing-environments/)

## 3. Turn an expectation into a check

On Day 9, you looked at the reply and compared it with your expected result. An **assertion** is a line of code that makes that comparison for you. **JavaScript** is the language you use for these checks in Postman. Put them under **Scripts → Post-response** so they run after the API replies. [Postman test scripts](https://learning.postman.com/docs/tests-and-scripts/write-scripts/test-scripts/)

```javascript
pm.test("Status is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Post ID is 1", function () {
    const post = pm.response.json();
    pm.expect(post.id).to.equal(1);
});
```

- `pm.test` gives each check a name that will appear in **Test Results**.
- `pm.response.to.have.status(200)` checks the reply's status code.
- `pm.response.json()` reads the JSON reply so JavaScript can use its fields. `post.id` is the value of its `id` field.
- `pm.expect(post.id).to.equal(1)` checks that the returned ID is the number `1`.

## 4. Hands-on practice with Postman and JSONPlaceholder

1. Sign in to the [Postman web app](https://web.postman.co/) with a free account. Use a workspace where you can add collections and environments. You can also use the Postman desktop app.
2. Under **Collections**, use the add button to create **Day 10 API Practice**.
3. Open **Environments** and create **JSONPlaceholder Practice**. Add a variable named `base_url` with the value `https://jsonplaceholder.typicode.com`, without a trailing slash. Select your environment in the top-right selector.
4. Add **Get post 1** inside your collection. Choose **GET** and enter `{{base_url}}/posts/1` as the URL. Paste the script from Section 3 into **Scripts → Post-response**, save the request, and select **Send**. Open **Test Results** and check that both assertions pass. [Sample post 1](https://jsonplaceholder.typicode.com/posts/1)
5. Add **Get post 2** to the same collection with `GET {{base_url}}/posts/2`. Paste the same script and send the request. Expect the status check to pass and the ID check to fail. Look at the JSON reply to see which ID the server actually returned. [Sample post 2](https://jsonplaceholder.typicode.com/posts/2)
6. For **Get post 2**, rename the second check to `Post ID is 2` and change `to.equal(1)` to `to.equal(2)`. Save and send the request again. Both checks should now pass.

| Run | Expected status check | Expected ID check | What you saw |
| --- | --- | --- | --- |
| **Get post 1** | Pass | Pass | Record both results. |
| **Get post 2** with the first script | Pass | Fail | Record the returned ID and the failed check. |
| **Get post 2** with the corrected script | Pass | Pass | Record both results. |

If Postman flags `{{base_url}}`, check that **JSONPlaceholder Practice** is selected and the variable name matches exactly. When a check fails, compare the request, the actual reply, and what the test expects. In Step 5, the request correctly asked for post 2 while the script still expected post 1.
