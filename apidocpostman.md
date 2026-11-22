---
title: API documentation for beginners
layout: default
---

# How to use Postman for API documentation

Good API documentation helps developers understand an API quickly and use it correctly. Postman lets you test an API and document it in the same place, so what you write always matches how the API behaves. This article shows you how to document a REST API by using the Postman web version.

## Introduction

Postman is an API platform that you use to design, test, document, and share APIs. Most people know it as a tool for sending API requests, but it does much more than documentation:

- **API testing.** Send requests and check responses. Write test scripts to validate status codes and response data.
- **Automation.** Run a group of requests together by using collection runs.
- **Mock servers.** Simulate an API before the back end is ready.
- **Monitoring.** Run collections on a schedule and get alerts when an API fails.
- **Collaboration.** Share collections and work with your team in a shared workspace.

In this article, you learn how to:

- Sign in to Postman and create a workspace.
- Import an API collection from your development team.
- Authenticate by using a bearer token.
- Send requests, view JSON responses, and check error codes.
- Write and publish API documentation.

### Prerequisites

Before you begin, make sure that you have:

- A Postman account, or a company ID or Gmail account that you can use to sign in.
- A JSON file from your development team. This file is typically a Postman collection or an OpenAPI definition.
- A modern web browser, such as Microsoft Edge or Google Chrome.

> **Note**
> The examples in this article use [DummyJSON](https://dummyjson.com), a free public REST API. Replace the values with the details from your own API when you document your product.

## Sign in to Postman

1. Open [https://www.postman.com](https://www.postman.com) in your browser.
1. Select **Sign In**.
1. Choose how you want to sign in:
   - To sign in with your company ID, select **Sign in with SSO**, enter your work email address, and follow the prompts from your organization.
   - To sign in with Gmail, select **Sign in with Google** and choose your account.
1. After you sign in, select **Launch Postman web** (or open the web workspace from your home page).

> **Note**
> The Postman web version sends requests through an agent. Select the agent icon at the bottom of the window and choose **Cloud Agent** to call public APIs. If you need to call an API on a private network or on `localhost`, use the Postman Desktop Agent.

## Create a workspace

A workspace is a shared space where you organize your collections, environments, and documentation. Create a separate workspace for each product or API so that your work stays organized.

1. In the top navigation, select **Workspaces**, and then select **Create Workspace**.
1. Select **Blank workspace**, and then select **Next**.
1. Enter a **Name**, for example, `Customer API documentation`.
1. Enter a **Summary** that describes the purpose of the workspace.
1. Choose the visibility:
   - **Personal**: Only you can see the workspace.
   - **Team**: Everyone on your team can see the workspace.
   - **Public**: Anyone on the internet can see the workspace.
1. Select **Create**.

> **Important**
> Choose **Personal** or **Team** while you draft. Make a workspace public only after you confirm that it doesn't contain tokens, passwords, or internal information.

## Import the JSON file from the development team

Your development team provides a JSON file that describes the APIs. When you import the file, Postman creates a collection that contains all the requests.

1. In your workspace, select **Import**.
1. Drag the JSON file into the dialog box, or select **Files** and browse to the file.
1. Review the import settings, and then select **Import**.
1. In the left pane, expand the new collection.

Verify the import:

- Check that all the folders and requests that your developers described appear in the collection.
- Open a few requests and confirm that the method, URL, headers, and body are present.

> **Tip**
> If the import fails, confirm that the file is valid JSON and that it's a Postman collection or an OpenAPI definition. Ask your developers to re-export the file if needed.

## Authenticate by using the Login API

Most APIs require authentication. The Login API returns a token that you use as a bearer token in all the other requests. In this example, you use the DummyJSON login endpoint.

### Set up the Login request

1. In the collection, open the **Login** request.
1. Confirm the following values. If you imported the file, Postman fills in most of these values for you.

   | Setting | Value |
   | --- | --- |
   | Method | `POST` |
   | URL | `https://dummyjson.com/auth/login` |
   | Header | `Content-Type: application/json` |

1. Select the **Body** tab, select **raw**, and then select **JSON** from the list.
1. Enter the request body:

   ```json
   {
     "username": "emilys",
     "password": "emilyspass",
     "expiresInMins": 30
   }
   ```

1. Select **Send**.

The API returns a response that contains the token:

```json
{
  "id": 1,
  "username": "emilys",
  "email": "emily.johnson@x.dummyjson.com",
  "firstName": "Emily",
  "lastName": "Johnson",
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Save the token as a variable

Instead of copying the token into every request, save it as a collection variable.

1. In the Login request, select the **Scripts** tab (or **Tests** tab, depending on your Postman version).
1. Select **Post-response**, and then add this script:

   ```javascript
   pm.collectionVariables.set("token", pm.response.json().accessToken);
   ```

1. Select **Send** again. Postman saves the token in the `token` variable.

### Use the token in other requests

1. Open any other request in the collection.
1. Select the **Authorization** tab.
1. In the **Auth Type** list, select **Bearer Token**.
1. In the **Token** box, enter `{{token}}`.

Postman adds the header `Authorization: Bearer <token>` to the request when you send it.

> **Tip**
> To apply the token to every request at once, set the **Authorization** tab at the collection level, and set each request to **Inherit auth from parent**.

## Review and configure an API request

When you import a JSON file, Postman fills in the method and URL for each request. Your job is to review the details and correct anything that's missing or wrong.

### Check the method and URL

In the request builder:

1. Select the HTTP method from the list on the left, such as `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`.
1. In the address bar, check the URL. Use a variable such as `{{baseUrl}}` for the base URL so that you can change it in one place.

### Example: add a product by using a REST API

In this example, you send a `POST` request to create a product.

1. Create a new request, or open **Add product** in the imported collection.
1. Set the method to `POST`.
1. Enter the URL: `https://dummyjson.com/products/add`
1. On the **Authorization** tab, select **Bearer Token** and enter `{{token}}`.
1. On the **Headers** tab, add the following headers:

   | Key | Value | Description |
   | --- | --- | --- |
   | `Content-Type` | `application/json` | Format of the request body. |
   | `Accept` | `application/json` | Format of the response. |

1. On the **Body** tab, select **raw** and **JSON**, and then enter the body parameters:

   ```json
   {
     "title": "Wireless mouse",
     "description": "A compact wireless mouse with a USB receiver.",
     "price": 19.99,
     "category": "accessories"
   }
   ```

1. Select **Send**.

### Add other parameters

Depending on the API, you can also use these parameters:

- **Query parameters.** On the **Params** tab, add key-value pairs that Postman appends to the URL. For example, `https://dummyjson.com/products?limit=5&skip=0&select=title,price` returns five products and only the `title` and `price` fields.
- **Path parameters.** Add a colon before a segment in the URL. For example, in `https://dummyjson.com/products/:id`, enter `1` as the value of `id` on the **Params** tab.
- **Variables.** Use `{{variableName}}` for values that change, such as the base URL or a user ID.

## View the JSON response

After you select **Send**, the response appears in the lower part of the request builder.

### Understand the response panel

| Area | What it shows |
| --- | --- |
| **Body** | The data that the API returns. |
| **Cookies** | Cookies that the server sets. |
| **Headers** | Response headers, such as `Content-Type`. |
| **Status** | The HTTP status code and message, for example, `201 Created`. |
| **Time and size** | How long the request took and how large the response is. |

### Example: a successful response

For the **Add product** request, the API returns a `201 Created` status and a response body similar to the following:

```json
{
  "id": 195,
  "title": "Wireless mouse",
  "description": "A compact wireless mouse with a USB receiver.",
  "price": 19.99,
  "category": "accessories"
}
```

### Choose a response view

On the **Body** tab, select one of the following views:

- **Pretty.** Formats the JSON with indentation and color. Use this view when you document response fields.
- **Raw.** Shows the unformatted text that the server returns.
- **Preview.** Renders HTML responses in the browser.

## Check error codes

Error responses are an important part of API documentation. Test the error conditions yourself so that you can document the real behavior of the API.

### Read the HTTP status codes

| Range | Meaning |
| --- | --- |
| `2xx` | The request succeeded. |
| `4xx` | The request has a problem, such as missing data or invalid credentials. |
| `5xx` | The server failed to process a valid request. |

### Test common errors

Change the request on purpose and select **Send**. The following table shows examples from the DummyJSON API. The exact messages vary by API.

| Status code | How to reproduce | Example response |
| --- | --- | --- |
| `400 Bad Request` | Send the Login request with a wrong password. | `{ "message": "Invalid credentials" }` |
| `401 Unauthorized` | Call `GET https://dummyjson.com/auth/me` without a token, or with an invalid token. | `{ "message": "Access Token is required" }` |
| `404 Not Found` | Call `GET https://dummyjson.com/products/0`. | `{ "message": "Product with id '0' not found" }` |
| `403 Forbidden` and `500 Internal Server Error` | Ask your development team how to reproduce these errors in a test environment. | Varies by API. |

### Capture the error response

For each error that you test:

1. Note the status code and the response body.
1. Save the response as an example. In the response panel, select **Save Response**, and then select **Save as example**.
1. Name the example clearly, for example, `401 Unauthorized - missing token`.

## Write the API documentation in Postman

Postman generates documentation from your collection. The content comes from the descriptions that you add and from the examples that you save.

### Add descriptions

You can add a description at three levels. Postman supports Markdown in all of them.

- **Collection.** Select the collection, and then select the **Overview** tab. Describe the purpose of the API, the base URL, and how to authenticate.
- **Folder.** Select a folder and add a description of the group of endpoints.
- **Request.** Open a request and select the documentation icon on the right (or the description area under the request name). Describe what the endpoint does.

### Document each part of an API request

For each endpoint, include the following information. The example uses the **Add product** request.

#### API definition

Describe the name and purpose of the endpoint.

```markdown
### Add product

Creates a new product in the catalog.
```

#### Method

State the HTTP method.

```markdown
**Method:** `POST`
```

#### Base URL and server

Give the base URL, and list the servers for each environment, if the API has more than one.

```markdown
**Base URL:** `https://dummyjson.com`
**Endpoint:** `/products/add`
```

| Environment | Server |
| --- | --- |
| Production | `https://api.example.com` |
| Test | `https://test-api.example.com` |

#### Authentication

Explain how the caller authenticates and how to get a token.

```markdown
This API uses bearer token authentication. Call `POST /auth/login`
to get an `accessToken`, and then send it in the `Authorization` header:

`Authorization: Bearer <accessToken>`
```

#### Request body parameters

List every parameter in a table.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | Yes | Name of the product. |
| `description` | string | No | Short description of the product. |
| `price` | number | No | Price of the product in US dollars. |
| `category` | string | No | Category that the product belongs to. |

#### Response

Show a sample response, and describe each field.

```json
{
  "id": 195,
  "title": "Wireless mouse",
  "price": 19.99
}
```

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Unique ID that the API assigns to the new product. |
| `title` | string | Name of the product. |
| `price` | number | Price of the product. |

#### Error codes

List the errors that a caller can get, and how to fix each one.

| Code | Message | Cause | Resolution |
| --- | --- | --- | --- |
| `400` | Invalid credentials | The user name or password is wrong. | Check your credentials, and try again. |
| `401` | Access Token is required | The request doesn't include a valid token. | Get a new token from the Login API, and add it to the request. |
| `404` | Product not found | The ID doesn't exist. | Check the ID, and try again. |

### Save example responses

Examples appear next to each request in the published documentation. For every request, save at least one success example and one example for each common error. For more information, see [Save an example](#check-error-codes) earlier in this article.

## Publish and share the documentation

### Preview the documentation

1. Select your collection in the left pane.
1. Select **View documentation** (or the documentation icon in the right pane) to see how the content looks to readers.
1. Check that every request has a description, parameters, and examples.

### Publish the documentation

1. In the documentation view, select **Publish**.
1. Review the settings, such as the environment and the visual style.
1. Select **Publish** to confirm.

Postman creates a public URL for your documentation.

> **Important**
> Published documentation is public. Before you publish, remove any real tokens, passwords, and internal URLs from the collection, the environment, and the examples.

### Share with your team

If you don't want to publish the documentation publicly, you can share it in these ways:

- Invite team members to the workspace so that they can view or edit the collection.
- Select **Share** on the collection to get a link for your team.

### Keep the documentation up to date

When the API changes, import the updated JSON file from your development team, review the changes, update your descriptions and examples, and publish again.

## Conclusion

Postman helps you test an API and document it in one place. You sign in, create a workspace, import the JSON file from your developers, and authenticate by using the Login API. Then you send requests, capture success and error responses, and describe each endpoint in the collection. When you're ready, you publish the documentation or share it with your team. Update it whenever the API changes so that your readers can rely on it.



For any query, contact me at **pankajsharmawriter@gmail.com**.

## Reference

-  [About me](./)