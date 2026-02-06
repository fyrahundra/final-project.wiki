# Min projektidé

## Projektnamn:
**Coursley**

## Målgrupp:
- Studenter
- Lärare

## Huvudsyfte:
Användare ska kunna skapa kurser och uppgifter (funktion för lärare). De ska kunna gå med i kurserna och göra och lämna in uppgifter (funktion för "elever"). 

## Varför valde jag detta:
Jag vill lära mig att bygga texteditors, förbättra min förståelse för UI/UX och möjligtvis testa på realtids uppdateringar med websockets

## Inspiration:
- Google classroom

# Teknisk implementation för Coursley

## 1. Dynamisk routing
**Vilka sidor/routes kommer jag ha:**
- /startsida
- /startsida/[course]
- /startsida/[course]/[assignment]
- /startsida/profile
- /login
- /adminDashboard

## 2. Databasmodeller
**Vilka huvudsakliga data-typer behöver jag:**
- User (id, name, email, password, profile_pic, role, createdAt, sessions)
- Course (id, name, users, assignments, owner, createdAt, joinCode)
- Assignment (id, title/name, description, content(JSON), createdAt)
- Session (id, token, createdAt, lastUsed, expiresAt, userAgent, ipAdress, deviceName)

## 3. Databasrelationer
**Hur är min data kopplad:**
- En course har många users och assignments¨
- En user fler sessions

## 4. Inloggning

**Vad kan inloggade användare göra som ej-inloggade inte kan:**

**Ej-inloggad:**
- Blir direkt skickad till login-sidan

**Inloggad:**
- Kan se webbsidan
- Kan använda webbsidans funktioner

## 5. Kryptering
**Vilken känslig data behöver skyddas:**
- Lösenord

## 6. Hosting i molnet
**Var planerar jag deploya:**
- Render

## 7. Realtidsdata
**Vad ska uppdateras live:**
- Assignments i courses
- Samarbeten på assignments (lägst prio)

## 9. Bilduppladdning
**Var använder jag bilder:**
- Profilbilder för användare

## 10. Layout groups
**Hur organiserar jag mina layout groups:**
- Vilka olika routes ska klumpas i olika grupper och därmed dela visuell layout och server-logik.
- (admin) -> adminDashboard
- (authenticated) -> startsida
- (public) -> login

## 11. Authentication tokens
**Hur hanterar jag säkra sessioner:**
- Säker cookie-hantering
- Session management