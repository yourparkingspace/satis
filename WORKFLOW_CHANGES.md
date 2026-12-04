# Required workflow changes

The dependency update in this PR requires PHP 8.4 or newer:

- `composer/satis` `dev-main` (currently resolved to `c407926`) requires `php ^8.4`.
- `symfony/process` `v8.0.13` (fixed version for CVE-2024-51736) requires PHP >= 8.4.
- `composer.json` now declares `config.platform.php = 8.4.0` so dependency
  resolution matches the runtime.

The build workflow pins PHP 8.2, so `composer install` would fail. Update it as
follows.

## `.github/workflows/github_pages.yml`

Replace the `php-version` input value in the "Setup PHP" step.

Remove:

```yaml
          php-version: '8.2'
```

Add:

```yaml
          php-version: '8.4'
```

Resulting step:

```yaml
      - name: Setup PHP
        uses: shivammathur/setup-php@verbose
        with:
          php-version: '8.4'
          tools: composer:2.x
```

Alternatively, keep PHP 8.2 by pinning `composer/satis` to the previously
locked commit (`a22f3a98f5505daa8440ee2f1d04f76c4ced87f5`), which supports
PHP 7.4/8.0+, and re-resolving without the PHP 8.4 platform override.
