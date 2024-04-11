## [Thunderclient tesztek](https://github.com/darkbeast0106/advertisement-app-backend/blob/main/thunder-collection_Advertisement%20app.json)

- Register: regisztráció tesztelése helyes adatokkal.
  - Status: 201
  - Válasz: Létrehozott felhasználó adatai
- RegisterInvalid: Regisztráció érvénytelen adatokkal
  - Status: 422
  - Response:
    ```json
    {
      "message": "The email field must be a valid email address. (and 2 more errors)",
      "errors": {
        "email": [
          "The email field must be a valid email address."
        ],
        "password": [
          "The password field must be at least 8 characters."
        ],
        "name": [
          "The name field is required."
        ]
      }
    }
    ```