# Todo

- [ ] **phpunit env guard test** (from tropotek, 2026-11-13). The dev containers export `.env`, and Laravel reads `$_SERVER` before `getenv()`, so a phpunit.xml value that is only an `<env>` is silently ignored. `phpunit.xml` already forces `<server>` values for APP_ENV, cache, DB, mail, session and queue, so nugget is covered today. Still worth doing:
  - add a unit test asserting `$_SERVER['APP_ENV'] === 'testing'`, `CACHE_STORE`/`SESSION_DRIVER`/`MAIL_MAILER` are `array`, and `DB_DATABASE` is `:memory:`, so a future phpunit.xml edit can't quietly point tests at the dev cache, sessions or SMTP (see tropotek `tests/Unit/TestEnvironmentTest.php`);
  - force the rest too (`APP_MAINTENANCE_DRIVER`, `BROADCAST_CONNECTION`), or drop the unforced `<env>` duplicates.
