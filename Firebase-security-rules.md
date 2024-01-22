
# Åtkomstregler för Firebase-databas

Regler som inför följande begränsningar på databasåtkomst genom Firebase:
* Alla kan läsa allas meddelanden.
* Enbart inloggade användare kan skapa meddelanden.
    * Användare kan bara lägga till meddelande med sig själva som skapare.
    * Nya meddelande måste åtminstone innehålla fälten 'authorid', 'authorname', 'date' och 'message' med rätt datatyp.
* Användare kan bara ändra i meddelanden de själva skapat.
    * Med undantag om det rör sig om en lägga till en gilla-markering/"like", som alla inloggade användare kan göra. 
    * Användare kan inte ändra skapare av ett meddelande de skapat.
    * Ändrade fält måste vara av rätt datatyp.
* Gilla-markeringar: 
    * Kontroll att användaren bara ökar eller minskar "like"-räknaren med 1.
    * Kontroll att användaren inte gilla-markerar ett meddelande mer än en gång. 
    * Koll att användaren inte lägger till gilla-markeringar i andras namn. 
    * Koll att användaren bara kan ångra gilla-markering på meddelanden de redan har gillat. 
* Användarprofil
    * Alla kan se profildata (bild och namn).
    * Användare kan bara ändra i sin egen användarprofil.
    * Användare kan bara ta bort sin egen användarprofil.
    * En ny användarprofil måste åtminstone innehålla fälten 'userid' och 'username' med rätt typ.

OBS! Användarkonton hanteras genom Firebase Authentication och således sparas inte e-postadresser eller lösenord i databasen.

## Regler
```
rules_version = '2';

service cloud.firestore {
	match /databases/{database}/documents {
		match /chatmeddelande/{document=**} {
				allow read: if true;
				allow delete: if request.auth != null && request.auth.uid == resource.data.authorid;
				allow update: if (request.auth != null && request.auth.uid == resource.data.authorid 
								&& isValidChatmeddelande(request.resource.data)
								&& !request.resource.data.diff(resource.data).affectedKeys().hasAny(['authorid'])) 
								|| (request.auth != null 
									&& request.resource.data.diff(resource.data).affectedKeys().hasOnly(['likes', 'likers'])
									&& request.resource.data.likes is number
									&& request.resource.data.likers is list
									&& (isValidAddLike(request.resource.data, resource.data, request.auth) || isValidUnLike(request.resource.data, resource.data, request.auth))
								);
				allow create: if request.auth != null && request.resource.data.keys().hasAll(['authorid', 'authorname', 'date', 'message'])
								&& isValidChatmeddelande(request.resource.data)
								&& request.resource.data.authorid == request.auth.uid;
		}
		match /userprofiles/{userId} {
				allow read: if true;
				allow update, delete: if request.auth != null && request.auth.uid == userId;
				allow create: if request.auth != null && request.resource.data.keys().hasAll(['userid', 'username'])
								&& request.resource.data.username is string
								&& request.resource.data.userid == request.auth.uid;
		}
		
		function isValidChatmeddelande(chatmeddelande) {
			return ((chatmeddelande.message is string)
				&& (('authorname' in chatmeddelande && chatmeddelande.authorname is string) || !('authorname' in chatmeddelande))
				&& (('authorname' in chatmeddelande && chatmeddelande.authorname.size() > 1) || !('authorname' in chatmeddelande))
				&& (('authorname' in chatmeddelande && chatmeddelande.authorname.size() <= 20) || !('authorname' in chatmeddelande))
				&& (('date' in chatmeddelande && chatmeddelande.date is timestamp) || !('date' in chatmeddelande))
				&& (('color' in chatmeddelande && chatmeddelande.color is string) || !('color' in chatmeddelande))
				&& (('likes' in chatmeddelande && chatmeddelande.likes is number) || !('likes' in chatmeddelande))
				&& (('likers' in chatmeddelande && chatmeddelande.likers is list) || !('likers' in chatmeddelande))
			);
		}
		
		function isValidAddLike(newData, currentData, authUser) {
			return ((('likers' in currentData && !(authUser.uid in currentData.likers)) || !('likers' in currentData))
				&& (('likes' in currentData && (newData.likes == currentData.likes + 1)) || (!('likes' in currentData) && newData.likes == 1 ))
				&& ((('likers' in currentData) && newData.likers.removeAll([authUser.uid]).hasOnly(currentData.likers.removeAll([authUser.uid]))) || (!('likers' in currentData) && (authUser.uid in newData.likers)))
			);
		}
		
		function isValidUnLike(newData, currentData, authUser) {
			return (('likers' in currentData)
				&& ('likes' in currentData)
				&& (currentData.likes > 0)
				&& (newData.likes == currentData.likes - 1) 
				&& (authUser.uid in currentData.likers)
				&& newData.likers.removeAll([authUser.uid]).hasOnly(currentData.likers.removeAll([authUser.uid]))
			);
		}
	}
}
```