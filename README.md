# Liberalerna - Säkerhetsbug Writeup

**Typ:** User Enumeration / Informationsläckage  
**Drabbad:** medlem.liberalerna.se  
**Status:** Fixad (rapporterad till CERT-SE)

## Sammanfattning

Jag hittade en sårbarhet i Liberalernas inloggningssystem som gjorde det möjligt att kontrollera om en given person är registrerad som partimedlem, utan att ha tillgång till något konto. Det räckte med att skriva in en e-postadress, ett personnummer eller ett telefonnummer i formuläret för glömt lösenord, och sedan läsa API-svaret i DevTools.

## Steg-för-steg

1. Gå till [medlem.liberalerna.se](https://medlem.liberalerna.se)
2. Klicka på **"Glömt lösenord"**
3. Skriv in en e-postadress, ett personnummer eller ett telefonnummer
4. Öppna webbläsarens DevTools (F12) och gå till fliken **Network**
5. Skicka formuläret och inspektera API-svaret

### Vad API:et returnerade

- Om personen **inte** finns i systemet: `"Not found"`
- Om personen **finns** i systemet: annan respons (t.ex. bekräftelse att återställningslänk skickats)

Denna skillnad i svar gjorde det möjligt att avgöra om någon är partimedlem hos Liberalerna.

## Proof of Concept

Se [poc.py](poc.py) för en fungerande implementation av attacken.

## Varför det är ett problem

Partimedlemskap är känslig personuppgift. Att kunna massverifiera personnummer eller e-postadresser mot Liberalernas medlemsregister innebär ett potentiellt integritetsintrång och strider mot GDPR-principer om dataminimering och konfidentialitet.

En angripare kunde exempelvis:
- Återskapa Luhns algoritm för att generera giltiga personnummer och på så sätt åsiktregistrera personer i partiet i stor skala
- Ta en lista med e-postadresser eller telefonnummer och automatiserat åsiktregistrera dem på samma sätt

## Disclosure

Sårbarheten rapporterades till **CERT-SE**, som vidarebefordrade informationen till Liberalerna. Buggen är nu åtgärdad.

*Denna README är delvis skapad med hjälp av AI.*
