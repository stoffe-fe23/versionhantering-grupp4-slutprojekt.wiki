# Sammanfattning
Funktioner i modules/api.js för att kommunicera med Firebase API för att hämta och lagra information i databas, och hantera användarkonton.

# Funktioner för användarhantering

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

## function userUpdateProfile(profileData)
Uppdatera sparad profil-information för den inloggade användaren. Parametern profileData måste vara ett objekt med en egenskap för varje profilfält vars värde skall ändras. Giltiga egenskapsnamn är { displayName, picture, color }.

### Returvärde
Funktionen returnerar ett Promise för när ändringen är slutförd och databasen är uppdaterad.

### Exempel
Ändra användarens namn till "John Doe".
``` javascript
const profileData = { displayName: "John Doe" };

userUpdateProfile(profileData).then((param) => {
	console.log("Profile updated!");
});
```

## function getCurrentUserProfile()
Hämta ut aktuell profil-information för den inloggade användaren. 

### Returvärde
Funktionen returnerar ett Promise vars callback-funktion får ett objekt med användarprofil-data som parameter. Objektet har följande egenskaper:
* uid
* displayName
* email
* verified
* phone
* picture
* color
* lastLogin

### Exempel
``` javascript
getCurrentUserProfile().then((currUser) => {
	const userEmail = document.querySelector("#logged-in-email");
	const userDate = document.querySelector("#logged-in-last");

	userEmail.innerHTML = `${currUser.displayName()} <span>(${currUser.email})</span>`;
	userDate.innerText = `last login: ${currUser.lastLogin}`;
});
```

## function createNewUser(userEmail, userPassword, userName)
Lägger till ett nytt användarkonto i systemet som kan posta meddelanden. Användaren blir automatiskt inloggad när kontot skapats. 

### Returvärde
Funktionen returnerar ett Promise med information om det nya användarkontot som parameter till callback-funktionen. 

### Fel
Om ett fel uppstod när användarkontot skulle skapas får code-parametern i error-objektet något av följande värde:
* auth/email-already-in-use: Om det redan finns ett användarkonto med den e-postadressen.
* auth/invalid-email: Om den angivna e-postadressen är ogiltig.
* auth/operation-not-allowed: Om möjligheten att skapa nya användarkonton är avstängd f.n.
* auth/weak-password: Om lösenordet är för dåligt för att få användas

### Exempel
``` javascript
createNewUser(newEmail, newPassword, newName).catch((error) => {
	const errorCode = error.code;
	const errorMessage = error.message;
	console.log("Error adding user", errorMessage, errorCode);
});
```

## function userIsLoggedIn(requireVerified = false)
Kontrollera om besökaren är en inloggad användare på sidan. Om parametern requireVerified är true måste användaren även ha bekräftat sitt konto (genom att klicka på länk i e-postmeddelande) för att räknas som inloggad. 

### Returvärde
Returnerar true om besökaren är inloggad (och verifierad om requireVerified  är true), annars false.

### Exempel
``` javascript
if (userIsLoggedIn()) {
	const inputField = document.querySelector("#change-name-input");
	inputField.value = getCurrentUserName();
}
```

## function setUserLoginCallback(callbackFunc)
Ställ in vilken callback-funktion som skall anropas när en användare har loggats in på sidan. Callback-funktionen kan exempelvis användas för att gömma inloggningsformuläret eller visa ett element som talar om vem som är inloggad. 

### Exempel
``` javascript
setUserLoginCallback(userLoggedInCallback);
```

## function setUserLogoffCallback(callbackFunc)
Ställ in vilken callback-funktion som skall anropas när en användare har loggats ut från sidan. Callback-funktionen kan exempelvis användas för att visa inloggningsformulär.

### Exempel
``` javascript
setUserLogoffCallback(userLoggedOffCallback);
```

## function userDelete(userPassword) 
Radera den aktiva/inloggade användaren från systemet. Användarens lösenord måste anges i userPassword parametern för att bekräfta borttagningen.

### Returvärde
Funktionen returnerar ett Promise för när borttagningen av användaren utförts. 

### Fel
Om något går fel vid borttagningen kastas en exception. Egenskapen error.code (om den är satt) innehåller felkod, exempelvis "auth/invalid-credential" om det angivna lösenordet inte stämmer.

### Exempel
``` javascript
document.querySelector("#user-delete-form").addEventListener("submit", (event) => {
	event.preventDefault();
	const userPassword = document.querySelector("#user-delete-password").value.trim();
	userDelete(userPassword).then(() => {
		console.log("User has been removed!");
	}).catch((error) => {
		console.error("Error removing user: ", error, (error.code !== undefined ? error.code : "N/A"));
	});
});
```

## function userSetPassword(oldPassword, newPassword)
Ändra den inloggade användarens lösenord. Både användarens nuvarande lösenord och önskat nytt lösenord måste anges.

### Returvärde
Funktionen returnerar ett Promise för när lösenordsändringen är slutförd. 

### Fel
Om något går fel vid lösenordsändringen kastas en exception. Egenskapen error.code (om den är satt) innehåller felkod, exempelvis "auth/invalid-credential" om det gamla lösenordet inte stämmer.

### Exempel
``` javascript
document.querySelector("#user-password-form").addEventListener("submit", (event) => {
	event.preventDefault();
	
	const currentPassword = document.querySelector("#user-password-old").value.trim();
	const newPassword = document.querySelector("#user-password-new").value.trim();
	const confirmPassword = document.querySelector("#user-password-confirm").value.trim();
	
	if (newPassword == confirmPassword) {
		userSetPassword(currentPassword, newPassword).then(() => {
			console.log("User password is changed!");
		}).catch((error) => {
			console.error("Error changing password: ", error, (error.code !== undefined ? error.code : "N/A"));
		});
	}
	else {
		console.error("New password and confirmation do not match.");
	}
});
```

## function userSendEmailVerification()
Skicka ett e-postmeddelande med en länk för att verifiera användarkontot till den inloggade användarens e-postadress. 

### Returvärde
Funktionen returnerar ett Promise för när verifierings-meddelandet har skickats. 

### Fel
Om något går fel vid skickandet kastas en exception.

### Exempel
``` javascript
createNewUser(newEmail, newPassword, newName).then(() => {
	userSendEmailVerification();
}).catch((error) => {
	console.error("Error creating user:", error.message, ( error.code !== undefined ? error.code : "0"));
});
```

## function getUserPicture(userId)
Hämtar bild för användaren med angivet användar-ID. 

### Returvärde
Returnerar ett Promise vars callback-funktion får som parameter URL till profil-bilden, eller en tom sträng om användaren inte har någon profilbild satt.

### Exempel
``` javascript
getUserPicture(messageData.authorid).then((userPicture) => {
	if (userPicture.length > 0) {
		setAuthorSignaturePicture(messageAuthor, userPicture);
	}
});
```

## function getIsUserId(userId)
Kontrollerar om den inloggade användaren har ett specifikt användar-ID.

### Returvärde
Funktionen returnerar true om den aktiva användaren har angivet användar-ID, annars false. Returnerar även false om användaren inte är inloggad.

### Exempel
``` javascript
if (getIsUserId(messageData.authorid)) {
	showEditButton(messageData);
}
```

## function userSetEmail(userPassword, newEmail)
Ändra den inloggade användarens e-postadress. Användarens lösenord måste anges i userPassword parametern för att bekräfta ändringen.

### Returvärde
Funktionen returnerar ett Promise för när ändringen av e-postadress har utförts. 

### Fel
Om något går fel vid ändringen kastas en exception. Egenskapen error.code (om den är satt) innehåller felkod, exempelvis "auth/invalid-credential" om det angivna lösenordet inte stämmer.

## Exempel
``` javascript
const emailInput = document.querySelector("email-change-input").value.trim();
const passwordInput = document.querySelector("email-change-password").value.trim();

userSetEmail(passwordInput, emailInput).then( () => {
	showStatusMessage("Your e-mail address has been updated.");
}).catch( (error) => {
	if ((error.code !== undefined) && (error.code == "auth/invalid-credential")) {
		showErrorMessage(`An error occurred when changing e-mail address: The entered password is incorrect.`);
	}
	else {
		showErrorMessage(`An error occurred when changing e-mail address: ${error.message} (${error.code})`);
	}
});
```

# Funktioner för meddelandehantering


## function getChatMessages(messageLimit = 30)
Hämta upp till messageLimit meddelanden från databasen i fallande kronologisk ordning (nyaste först).

### Returvärde
Funktionen returnerar ett Promise vars callback-funktion får som parameter ett objekt som innehåller Message-objekt som egenskaper. Egenskapernas namn är en unik identifierare (meddelande-id) för meddelandet den innehåller. Message-objekten innehåller följande egenskaper:
* authorid
* authorname
* date
* message

### Exempel
``` javascript
getChatMessages(20).then((dbData) => {
	const outputBox = document.querySelector("#output");

	for (const msgID in dbData) {
		console.log(`Meddelande från ${dbData[msgID].authorname}: ${dbData[msgID].message}`);
		outputBox.appendChild(newOutputMessage(dbData[msgID], msgID));
	}
});
```

## function getChatMessagesOnUpdate(messageLimit = 30, onUpdateCallback) 
Hämta upp till messageLimit meddelanden från databasen i fallande kronologisk ordning (nyaste först). Funktionen returnerar inte resultatet direkt utan anropar callback-funktionen som sätts i onUpdateCallback parametern så fort något meddelande läggs till, ändras eller tas bort i databasen. Detta sker löpande så länge besökaren är kvar på sidan. 

**OBS! Anropa bara denna funktion en gång när sidan laddas.**

### Returvärde
Handler som kan användas för att avbryta anslutningen till databasen vid behov. 

### Exempel
``` javascript
function initializeMessageBoard(displayMax) {
    messagesListener = getChatMessagesOnUpdate(displayMax, onMessagesUpdateCallback);
}
```

## function addChatMessage(messageText, noteColor = '')
Lägg till ett nytt meddelande i databasen. Om noteColor är satt till ett hexadecimalt RGB-värde får meddelandet den bakgrundsfärgen när det visas.

### Returvärde
Funktionen returnerar ett Promise för när meddelandet sparats vars callback-funktion får ett objekt som innehåller information om meddelandet.

### Exempel
``` javascript
const messageInput = document.querySelector("#store-value").value.trim();

addChatMessage(messageInput).then((newDoc) => {
	console.log("Nytt meddelande skapat", newDoc.path, newDoc.id, newDoc);
});
```
## function deleteChatMessage(messageid)
Ta bort ett meddelande från databasen med angiven identifierare. Observera att användare enbart kan radera meddelanden de själv har skapat.

### Returvärde
Ett Promise för när meddelandet raderats.

### Fel
Om meddelandet inte finns eller den aktiva användaren inte skapade meddelandet kastas exceptions.

### Exempel 
``` javascript
const messageId = messageElement.getAttribute("messageid");
deleteChatMessage(messageId).catch((error) => {
	console.error("Error deleting message:", error);
});
```

## function editChatMessage(messageid, newMessageText)
Redigera textinnehållet i ett befintligt meddelande i databasen med angiven identifierare. Observera att användare enbart kan redigera meddelanden de själv har skapat.

### Returvärde
Ett Promise för när ändringarna i meddelandet har sparats.

### Fel
Om meddelandet inte finns eller den aktiva användaren inte skapade meddelandet kastas exceptions.

### Exempel 
``` javascript
const messageId = messageElement.getAttribute("messageid");
const messageText = messageElement.querySelector("textarea").value.trim();

editChatMessage(messageId, messageText ).catch((error) => {
	console.error("Error editing message:", error);
});
```

# Funktioner för databashantering

## function dbStoreDocument(db, collectionName, documentData, documentName)
Spara ett nytt dokument i databasen i angiven collection. Parametern documentnData är ett objekt vars egenskaper sparas i dokumentet. Om documentName parametern utelämnas genererar databasen automatiskt ett unikt namn för dokumentet.

### Returvärde
Funktionen returnerar ett Promise för när dokumentet blivit sparat, vars callback-funktion får ett objekt som parameter med information om det sparade dokumentet.

### Exempel
``` javascript
dbStoreDocument(db, "chatmeddelande", {
	date: Timestamp.fromDate(new Date()),
	message: messageText,
	authorname: currentUser.displayName,
});
```

## function dbDeleteDocument(db, collectionName, documentName) 
Ta bort ett dokument från angiven collection i databasen. Parametern documentName ska innehålla namnet på ett sparat dokument som ska raderas.

### Returvärde
Funktionen returnerar ett Promise för när dokumentet blivit raderat.

### Exempel
``` javascript
const messageId = document.querySelector("message").getAttribute("message-id");
dbDeleteDocument(db, "chatmeddelande", messageId);
```

## function dbGetCollectionDocuments(db, collectionName, sortResultBy, resultLimit)
Hämtar ut upp till resultLimit dokument ifrån angiven collection. Urvalet är sorterat enligt sortResultBy parametern, som är en array med två nycklar: [sortBy, sortOrder]. Det första elementet i sortResultBy-arrayen måste vara namnet på en egenskap i databas-dokumenten (t.ex. "name" eller "date") som urvalet skall sorteras efter. Det andra elementet måste vara antingen "asc" eller "desc" för att bestämma stigande eller fallande sorteringsordning.

### Returvärde
Funktionen returnerar ett Promise för när dokumenten är hämtade, vars callback-funktion får en array som parameter som innehåller alla dokument som hämtats ut.

### Exempel
Hämta ut de 20 senaste (enligt fältet "date") dokumenten i den collection som heter "chatmeddelande".
``` javascript
dbGetCollectionDocuments(db, 'chatmeddelande', ["date", "desc"], 20).then((dbData) => {
	if ((dbData !== undefined) && (dbData !== null) && Array.isArray(dbData) && (dbData.length > 0)) {
		for (const dataItem of dbData) {
			console.log("Document ", dataItem.docname, " contains ", dataItem.data):
		}
	}
});
```

## function dbSetCollectionDocumentsListener(db, collectionName, sortResultBy, resultLimit, onUpdateCallback)
Hämta ut och bevaka upp till resultLimit dokument från collection collectionName, sorterade enligt sortResultBy-parametern. Resultatet skickas som parameter till callback-funktionen i onUpdateCallback, Denna funktion körs också hädanefter så fort något ändras i databasen i omfattade dokument (t.ex. ett nytt dokument skapas som matchar kriteriet att visas, ett dokuments innehåll ändras, eller ett dokument tas bort).

### Returvärde
Ett objekt som kan användas för att avbryta bevakningen.

### Exempel
Hämta ut och bevaka de 20 senaste meddelandena i collection 'chatmeddelande' och kör funktionen updateMessageBoard() så fort något ändras i omfattade dokument. 
``` javascript
const listener = dbSetCollectionDocumentsListener(db, 'chatmeddelande', ["date", "desc"], 20, updateMessageBoard);
```

