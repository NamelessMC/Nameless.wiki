These environment variables define defaults for fields in the installer

| Variable | Scope | Introduced in | Value | Description
| - | - | - | - | -
NAMELESS_DEBUGGING | NamelessMC | pr13 | any | Enable debugging
NAMELESS_HOSTNAME | Installer, CLI installer | ? | string | Default value for hostname in installer
NAMELESS_HOSTNAME_HIDE | Installer | pr11 | any | Hide hostname option in the installer
NAMELESS_PATH | Installer, CLI installer | ? | string | Default value for path in installer
NAMELESS_PATH_HIDE | Installer | pr11 | any | Hide path option in installer
NAMELESS_FRIENDLY_URLS | Installer, CLI installer | ? | true/false | Default value for friendly urls during installer
NAMELESS_FRIENDLY_URLS_HIDE | Installer | pr11 | any | Hide friendly urls option during installer
NAMELESS_DATABASE_ADDRESS | Installer, CLI installer | ? | string | Default value in installer
NAMELESS_DATABASE_PORT | Installer, CLI installer | ? | int | Default value in installer
NAMELESS_DATABASE_USERNAME | Installer, CLI installer | ? | string | Default value in installer
NAMELESS_DATABASE_PASSWORD | Installer, CLI installer | ? | string | Default value in installer
NAMELESS_DATABASE_NAME | Installer, CLI installer | ? | string | Default value in installer
NAMELESS_DATABASE_CHARSET | Installer, CLI installer | ? | string | Default value in installer
NAMELESS_DATABASE_ENGINE | Installer, CLI installer | ? | string | Default value in installer
NAMELESS_SITE_NAME | Installer, CLI installer | ? | string | Default value in installer
NAMELESS_SITE_CONTACT_EMAIL | Installer, CLI installer | ? | string | Default value in installer
NAMELESS_SITE_OUTGOING_EMAIL | Installer, CLI installer | ? | string | Default value in installer
NAMELESS_ADMIN_USERNAME | Installer | ? | string | Default value in installer
NAMELESS_ADMIN_EMAIL | Installer | ? | string | Default value in installer
NAMELESS_ADMIN_PASSWORD | CLI installer | pr13 | string | Password for admin account created during installation
NAMELESS_DEFAULT_LANGUAGE | CLI installer | pr13 | language short code (?) | 
NAMELESS_DISABLE_EMAIL_VERIFICATION | CLI installer | pr13 | any | Disable email verification
NAMELESS_AUTO_INSTALL | Docker | pr13 | Run cli installer if config.php doesn't exist