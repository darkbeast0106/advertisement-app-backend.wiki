# Adatmodell

![Adatmodell](https://github.com/darkbeast0106/advertisement-app-backend/blob/main/adatmodell.png)

## Users

Felhasználók adatait tárolja

- **id**: A felhasználó azonosítója
- **name**: A felhasználó teljes neve
- **email**: A felhasználó e-mail címe, bejelentkezéshez ezt használja
- **password**: A felhasználó jelszava, hashelve
- **remember_token**: "Emlékezz rám" funkció megvalósításához használt token, az alkalmazás nem használja, viszont laravel felhasználónál kötelező.
