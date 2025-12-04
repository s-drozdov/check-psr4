# checkPsr4

A simple bash tool for PSR-4 project analysis

## Installation

```bash
composer require --dev s-drozdov/check-psr4
```

## Manual use

```bash
./vendor/bin/checkPsr4
```

## Using on precommit hook

### Install cghooks tool

```bash
composer require --dev 'brainmaestro/composer-git-hooks:^3.0'
```

### Setup composer.json

```json
    "extra": {
        "hooks": {
            "config": {
                "stop-on-failure": ["pre-commit"]
            },
            "pre-commit": [
                "./vendor/bin/checkPsr4"
            ]
        }
    }
```

### Update cghooks

```bash
./vendor/bin/cghooks update
```
