---
title: How to document a REST API with OpenAPI and Swagger
layout: default
---

---
title: How to document a REST API with OpenAPI and Swagger
---

# How to document a REST API with OpenAPI and Swagger

## Introduction

If you've documented APIs by using request collections in a tool such as Postman, you already understand endpoints, parameters, and responses. This article shows you how to describe the same information in an OpenAPI file and turn it into interactive documentation with Swagger.

### Who this article is for

This article is for technical writers who have documented REST APIs but are new to OpenAPI and Swagger.

### What you'll learn

You'll learn how to:

- Read and write basic YAML.
- Create an OpenAPI file.
- Document requests, responses, and authentication.
- Check, test, and publish your documentation.

### Prerequisites

Before you begin, make sure you have:

- A basic understanding of REST APIs and HTTP methods.
- A web browser.
- A GitHub account, if you want to publish your documentation.

## OpenAPI and Swagger basics

### What the OpenAPI Specification is

The OpenAPI Specification (OAS) is a standard format for describing HTTP APIs. You write the description in a YAML or JSON file that both people and tools can read.

This article uses OpenAPI 3.0.3. Newer versions are available, so check which version your team and tools support.

### What Swagger is

Swagger is a set of tools that work with OpenAPI files:

| Tool | What it does |
| --- | --- |
| Swagger Editor | Lets you write an OpenAPI file and preview it. |
| Swagger UI | Displays an OpenAPI file as interactive documentation. |
| Swagger Codegen | Generates client libraries and server code from an OpenAPI file. |

### How OpenAPI and Swagger work together

OpenAPI is the format. Swagger is the toolset. You write the API description once in the OpenAPI format, and Swagger tools turn it into a web page that readers can explore.

## From API collections to OpenAPI

### How familiar terms map to OpenAPI terms

| In a Postman collection | In an OpenAPI file |
| --- | --- |
| Collection | The whole OpenAPI file |
| Folder | `tags` |
| Request | An operation, such as `get` or `post`, under a path |
| Base URL variable | `servers` |
| Params tab | `parameters` |
| Body tab | `requestBody` |
| Saved response or example | `responses` and `examples` |
| Authorization tab | `securitySchemes` and `security` |

### What changes in your workflow

In a collection, you build and send requests. In OpenAPI, you describe what requests and responses are allowed. You also define each field's data type and whether it's required.

### When to use each tool

- Use Postman to explore an API, send requests, and confirm how it behaves.
- Use an OpenAPI file as the source of your reference documentation.
- Use Swagger tools to write, preview, and publish that file.

## Set up your tools

### Use Swagger Editor in your browser

1. Go to [Swagger Editor](https://editor.swagger.io).
2. Delete the sample content in the left pane.
3. Enter your own content. The preview in the right pane updates as you type.

Keep a local copy of your work, and don't paste passwords, keys, or confidential information into online tools.

### Use VS Code (optional)

To work locally:

1. Open VS Code.
2. Select **Extensions**, and then install an OpenAPI or Swagger preview extension.
3. Create a file named `openapi.yaml`.

## Learn just enough YAML

YAML is a plain-text format that uses indentation to show structure.

### Key-value pairs

Write a key, a colon, a space, and then a value:

```yaml
title: Library API
version: 1.0.0
```

### Indentation

Indented lines belong to the line above them. Use spaces, not tabs. Two spaces for each level is a common choice.

```yaml
info:
  title: Library API
  version: 1.0.0
```

### Lists

Start each list item with a hyphen and a space:

```yaml
tags:
  - name: Books
  - name: Members
```

## Understand the structure of an OpenAPI file

Here's a small but valid OpenAPI file:

```yaml
openapi: 3.0.3
info:
  title: Library API
  version: 1.0.0
servers:
  - url: https://api.example.com/v1
paths: {}
components: {}
```

### `openapi` and `info`

`openapi` is the version of the specification. `info` describes your API, including its title, version, and purpose.

### `servers`

`servers` lists the base URLs where the API runs.

### `paths`

`paths` lists your endpoints, such as `/books`, and the operations that each one supports.

### `components`

`components` stores definitions that you want to reuse, such as data models and security schemes.

## Write your first API document

In this section, you document a sample Library API. The server address is an example and isn't a real service.

### Gather details from your existing API requests

For each request, note:

- The method and path.
- Path, query, and header parameters.
- The request body and its required fields.
- Success and error responses.
- The authentication method.

Confirm these details with a developer. A saved request shows one example, not every rule.

### Add API information and server URL

```yaml
openapi: 3.0.3
info:
  title: Library API
  description: Manage the books in a library.
  version: 1.0.0
servers:
  - url: https://api.example.com/v1
```

### Document a GET request

```yaml
paths:
  /books:
    get:
      summary: List books
      description: Returns the books in the library.
      responses:
        "200":
          description: A list of books.
```

### Add path and query parameters

A query parameter filters or changes the result. Add it under the `get` operation:

```yaml
      parameters:
        - name: author
          in: query
          required: false
          description: Returns only books by this author.
          schema:
            type: string
```

A path parameter identifies one item. Add a new path under `paths`. Path parameters are always required.

```yaml
  /books/{bookId}:
    get:
      summary: Get a book
      parameters:
        - name: bookId
          in: path
          required: true
          description: The unique ID of the book.
          schema:
            type: integer
      responses:
        "200":
          description: The requested book.
```

### Document a POST request with a request body

Add a `post` operation under `/books`, at the same level as `get`:

```yaml
    post:
      summary: Add a book
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - title
                - author
              properties:
                title:
                  type: string
                author:
                  type: string
      responses:
        "201":
          description: The book was added.
```

### Describe responses and error codes

Explain what each status code means and what the reader can do about an error:

```yaml
      responses:
        "201":
          description: The book was added.
        "400":
          description: The request is invalid. Check that you included a title and an author.
        "401":
          description: Your API key is missing or invalid.
```

### Add examples

Examples show readers what real data looks like. Add them next to the schema:

```yaml
          application/json:
            schema:
              type: object
            example:
              title: The Guide
              author: R. K. Narayan
```

## Reuse content with components

### Create reusable schemas

A *schema* describes the shape of your data. Define it once under `components`:

```yaml
components:
  schemas:
    NewBook:
      type: object
      required:
        - title
        - author
      properties:
        title:
          type: string
          example: The Guide
        author:
          type: string
          example: R. K. Narayan
```

### Reference them with `$ref`

Use `$ref` to point to the definition:

```yaml
            schema:
              $ref: "#/components/schemas/NewBook"
```

When the data model changes, you update it in one place.

## Document authentication

Define each authentication method under `components`, and then apply it with `security`.

### API keys

```yaml
components:
  securitySchemes:
    ApiKeyAuth:
      type: apiKey
      in: header
      name: X-API-Key
security:
  - ApiKeyAuth: []
```

### Bearer tokens

```yaml
components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
security:
  - BearerAuth: []
```

Use only the method that your API supports.

## Check and test your documentation

The following file combines the previous steps and uses an API key. Paste it into Swagger Editor.

```yaml
openapi: 3.0.3
info:
  title: Library API
  description: Manage the books in a library.
  version: 1.0.0
servers:
  - url: https://api.example.com/v1
security:
  - ApiKeyAuth: []
paths:
  /books:
    get:
      summary: List books
      description: Returns the books in the library.
      parameters:
        - name: author
          in: query
          required: false
          description: Returns only books by this author.
          schema:
            type: string
      responses:
        "200":
          description: A list of books.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/Book"
        "401":
          description: Your API key is missing or invalid.
    post:
      summary: Add a book
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/NewBook"
      responses:
        "201":
          description: The book was added.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Book"
        "400":
          description: The request is invalid. Check that you included a title and an author.
        "401":
          description: Your API key is missing or invalid.
  /books/{bookId}:
    get:
      summary: Get a book
      parameters:
        - name: bookId
          in: path
          required: true
          description: The unique ID of the book.
          schema:
            type: integer
      responses:
        "200":
          description: The requested book.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Book"
        "401":
          description: Your API key is missing or invalid.
        "404":
          description: No book has this ID.
components:
  securitySchemes:
    ApiKeyAuth:
      type: apiKey
      in: header
      name: X-API-Key
  schemas:
    NewBook:
      type: object
      required:
        - title
        - author
      properties:
        title:
          type: string
          example: The Guide
        author:
          type: string
          example: R. K. Narayan
    Book:
      type: object
      required:
        - id
        - title
        - author
      properties:
        id:
          type: integer
          example: 101
        title:
          type: string
          example: The Guide
        author:
          type: string
          example: R. K. Narayan
```

### Fix validation errors

Swagger Editor shows errors when the file doesn't follow the specification. Start with the first error, because one mistake can cause several messages.

### Send test requests with **Try it out**

1. Replace the example server URL with the URL of your test server.
2. Select **Authorize**, and then enter a test API key.
3. Expand an operation, and then select **Try it out**.
4. Enter any required values, and then select **Execute**.
5. Compare the response with your documentation.

Requests from a browser might fail if the server doesn't allow cross-origin resource sharing (CORS). Ask your developer to check this setting. Avoid testing with production data.

## Publish your documentation

### Display it with Swagger UI

Create a file named `api-docs.html` with this content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Library API</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui.css">
</head>
<body>
  <div id="swagger-ui"></div>
  <script src="https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui-bundle.js"></script>
  <script>
    SwaggerUIBundle({ url: "openapi.yaml", dom_id: "#swagger-ui" });
  </script>
</body>
</html>
```

### Host it on GitHub Pages

1. Add `api-docs.html` and `openapi.yaml` to the same folder in your repository.
2. Commit and push your changes to a new branch.
3. Create a pull request, and then merge it.
4. In your repository, select **Settings** > **Pages**, and confirm that GitHub Pages is turned on.
5. Open `api-docs.html` on your published site.

## Best practices

### Write clear summaries and descriptions

Start each summary with a verb, such as *List*, *Get*, or *Add*. Use the description to explain behavior, limits, and requirements.

### Use consistent terms

Use one term for one concept. For example, don't switch between *member* and *user* for the same person.

### Keep the file up to date

Store the file with your source content, and update it in the same release as the API. Ask developers to review changes.

## Common mistakes and how to fix them

| Mistake | How to fix it |
| --- | --- |
| Using tabs in YAML | Replace tabs with spaces. |
| Incorrect indentation | Align items that belong to the same level. |
| Missing response description | Add a `description` to every response. |
| Path parameter not defined | Define it with `in: path` and `required: true`. |
| Broken `$ref` | Check the spelling and capitalization of the path. |
| Two `components` sections | Combine them into one. |

## Conclusion

OpenAPI gives you a standard way to describe an API, and Swagger turns that description into interactive documentation.
The knowledge you gained from documenting API requests still applies.
Start with one endpoint, check it often, and add more as you gain confidence.
Keep the file accurate and reviewed so that developers can rely on it.


For any query, contact me at **pankajsharmawriter@gmail.com**.

## Reference

-  [About me](./)