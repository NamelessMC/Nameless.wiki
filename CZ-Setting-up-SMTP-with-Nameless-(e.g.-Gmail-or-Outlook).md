Pokud nefunguje výchozí konfigurace e-mailů, lze v Nameless nastavit Gmail nebo SMTP.

Abyste tak učinili, jděte do `Panel -> Konfigurace -> E-maily` a povolte možnost `Povolit PHPMailer?`. Pole pod danou možností je potřeba vyplnit podle návodu níže.

## Email Profi
- Uživatelské jméno je vaše e-mailová schránka (i s částí za zavináčem)
- Heslo je heslo k vaší e-mailové schránce
- Název je název vašeho webu
- Hostitel je `smtp.seznam.cz`
- Port je `465`
- V souboru `core/email.php` nastavte hodnotu `secure` na `ssl`

## Gmail
- Uživatelské jméno je vaše Gmailová adresa
- Heslo je heslo k vašemu Gmailovému účtu
- Název je název vašeho webu
- Hostitel je `smtp.gmail.com`
- [Povolte přístup méně zabezpečených aplikací](https://myaccount.google.com/lesssecureapps)

## Outlook / Hotmail / Live
- Uživatelské jméno je vaše e-mailová adresa (např. david@outlook.cz nebo radek@hotmail.fr)
- Heslo je heslo k vašemu e-mailovému účtu
- Název je název vašeho webu
- Hostitel je `smtp-mail.outlook.com`
- Port je 587
- V souboru `core/email.php` nastavte hodnotu `secure` na `starttls`

## Jiný SMTP server
- Uživatelské jméno je e-mailová adresa vašeho SMTP serveru
- Heslo je heslo vaší e-mailové adresy
- Název je název vašeho webu
- Hostitel je adresa vašeho SMTP serveru, jako je například IP adresa vašeho SMTP serveru