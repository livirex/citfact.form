# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

This is **citfact.form** — a Form Generator module for 1C-Bitrix CMS. It generates HTML forms from HighLoad Infoblock user fields. It is a PHP module (not a standalone app) that requires a full Bitrix CMS installation to run end-to-end.

### System dependencies

- **PHP 8.2** (installed via `ppa:ondrej/php`). The codebase declares `>=5.3.3` but a modern PHP is fine for static analysis and linting.
- **Composer** (installed globally at `/usr/local/bin/composer`).
- **PHP_CodeSniffer** (installed globally via `composer global require`). Binary at `~/.config/composer/vendor/bin/phpcs`.

### Important caveats

- **`short_open_tag` must be `On`** in `/etc/php/8.2/cli/php.ini`. Several template files (`user_type.php`) use short PHP open tags (`<?` instead of `<?php`). Without this setting, `php -l` will report false parse errors on those files.
- **`lib/HighLoadManager.php` has a PHP 8.0 incompatibility**: line 49 uses an unparenthesized nested ternary (`a ? b : c ? d : e`), which is a fatal error in PHP 8.0+. This is a pre-existing issue in the codebase (written for PHP 5.3.3). It does not affect linting or static analysis of other files.
- **`composer install` fails** because `composer.json` requires `composer/installers: dev-master`, but that branch was renamed to `dev-main` upstream. Use `composer dump-autoload --no-plugins` instead to generate the autoloader. The `composer/installers` package is only needed when installing this module into a Bitrix project, not for development.
- **Autoloading**: The `composer.json` PSR-0 config maps `Citfact\Form\` to `lib/`, but the file layout is flat (`lib/HighLoadGenerator.php`, not `lib/Citfact/Form/HighLoadGenerator.php`). In a real Bitrix environment, autoloading is handled by `CModule::AddAutoloadClasses` in `include.php`. For standalone scripts, use `require_once 'lib/HighLoadGenerator.php'` directly.

### Development commands

| Task | Command |
|------|---------|
| Regenerate autoloader | `composer dump-autoload --no-plugins` |
| Syntax check all PHP files | `find . -name "*.php" -not -path "./vendor/*" -exec php -l {} \;` |
| Lint library code (PSR-2) | `~/.config/composer/vendor/bin/phpcs --standard=PSR2 --extensions=php lib/` |
| Verify class loading | `php -r "require_once 'lib/HighLoadGenerator.php'; echo (new ReflectionClass('Citfact\Form\HighLoadGenerator'))->getName();"` |

### Scope limitations

This module **cannot be run end-to-end** without a 1C-Bitrix CMS installation (requires Apache/Nginx, MySQL, and the Bitrix framework with `highloadblock` and `iblock` modules). Development verification is limited to syntax checks, linting, static analysis, and class reflection.
