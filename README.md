# bitcoinalias

Django project that registers a Bitcoin address under an alias by creating a
BigchainDB asset. A single form takes an alias and an address, generates a
BigchainDB key pair, validates the address with Base58Check, and submits a
`CREATE` transaction to a BigchainDB node.

## What it does

- `bdbAssetCreator/forms.py` defines `AliasForm` with `aliasString`
  (max 150 characters) and `bitcoinAddress` (max 35 characters).
- `bdbAssetCreator/views.py` defines `HomePageView`, a Django `FormView` using
  `home.html`; on valid submission it calls `form.get_data()`.
- `bitcoin_alias/asset_handling/create_user.py` generates a BigchainDB key pair
  with `bigchaindb_driver.crypto.generate_keypair` and stores the alias and
  address after checking the address.
- `bitcoin_alias/asset_handling/bitcoin_address_format_checker.py` validates an
  address by attempting `base58.b58decode_check`.
- `bitcoin_alias/asset_handling/asset_template.py` builds asset data
  `{"data": {"address_alias_pair": {"bitcoin_address": ...}}}` with metadata
  `{"updated_alias": alias}`, prepares/fulfills a `CREATE` transaction and
  commits it to `https://test.ipdb.io/`. It also has a `transfer_asset` method
  for updating the alias and transfering ownership.
- `bdbAssetCreator/models.py` defines `TransactionId` with a single
  `Id = CharField(max_length=64)`.

## Layout

```
manage.py                     Django entry point
Pipfile, Pipfile.lock         dependencies (Python 3.6)
bitcoin_alias/                project package
  settings.py                 sqlite3 database, DEBUG=True, app bdbAssetCreator
  urls.py                     admin/ plus bdbAssetCreator.urls
  templates/base.html, home.html
  asset_handling/             user, asset template, address checker
bdbAssetCreator/              the single Django app
  forms.py, views.py, urls.py, models.py, admin.py, apps.py
  migrations/__init__.py      (no migration files)
```

## Requirements

From `Pipfile`: `django` and `bigchaindb-driver`, with `python_version = "3.6"`.
`base58` is imported by the address checker but is not listed in the Pipfile
(it is pulled in by `bigchaindb-driver`).

Network access to a BigchainDB node is required; the asset module hard-codes the
public test node `https://test.ipdb.io/`. Python 3.6 is end-of-life, and a
current Django will not install on it, so pin the Django version from
`Pipfile.lock`.

## Build / Run

Standard Django management commands (from the repository root):

```sh
pipenv install
pipenv run python manage.py migrate
pipenv run python manage.py runserver
```

The site is then served at `http://127.0.0.1:8000/`, rendering the alias form.

## Tests

`bdbAssetCreator/tests.py` exists but is the empty Django stub. There are no
tests in the repository.

## Status / Notes

- `AliasForm.get_data` is declared as `get_data(self, request)` but is called
  as `form.get_data()` from `HomePageView.form_valid`, which raises
  `TypeError`.
- `Asset.create_asset()` returns the transaction id string, while the form
  calls `transaction_id.save()` on it, which raises `AttributeError`.
- The `migrations/` directory contains only `__init__.py`, so `migrate` creates
  no table for `bdbAssetCreator.TransactionId`.
- `settings.py` contains a committed `SECRET_KEY` and `DEBUG = True`.
- There is no license file in the repository.
