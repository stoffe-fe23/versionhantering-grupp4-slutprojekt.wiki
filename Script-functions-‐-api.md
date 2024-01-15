# Funktioner i api.js

## function userLogin(loginName, loginPassword)

Logga in användaren med angiven e-postadress (loginName) och lösenord (loginPassword). Callback-funktionen som ställts in med setUserLoginCallback() körs när inloggningen är slutförd.

### Returvärde
Funktionen returnerar ett Promise vars callback-funktion får ett objekt som parameter som innehåller information om det inloggade användarkontot.

### Fel
Om något fel uppstår under inloggningen sätts code-egenskapen på error-objektet till något av följande:
* auth/invalid-email: Om e-postadressen är ogiltig.
* auth/user-disabled: Om användarkontot har blivit deaktiverat.
* auth/user-not-found: Om det inte finns något användarkonto med angiven e-postadress.
* auth/wrong-password: Om angivet lösenord är felaktigt. 
* auth/invalid-credential: Om användarkontot inte existerar(?)

### Exempel
``` javascript
userLogin(loginName, loginPassword).catch((error) => {
	const errorCode = error.code;
	const errorMessage = error.message;
	console.error("LOGIN ERROR", errorMessage, errorCode);
});
```

## function userLogoff()

Logga ut den aktiva användaren från sidan. Callback-funktionen som ställts in med setUserLogoffCallback() körs när inloggningen är slutförd.

### Returvärde
Funktionen returnerar ett Promise för när utloggningen är slutförd.

### Exempel
``` javascript
if (userIsLoggedIn()) {
	userLogoff();
}
```

## function getCurrentUserName()

Hämta namnet på den inloggade användaren.

### Returvärde
Sträng med namnet på den inloggade användaren.

### Fel
Om ingen användare är inloggad, eller den inloggade användaren inte har angett något namn, returneras "No name" istället.

### Exempel
``` javascript
const inputField = document.querySelector("#change-name-input");
inputField.value = getCurrentUserName();
```