# Mono Icons for PHP

The Mono Icons icon set from [Iconify](https://iconify.design), as a PHP enum with every icon name, plus the set's Iconify JSON data.

> [!IMPORTANT]
> This package is generated automatically by [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets) from the [`iconify/json`](https://github.com/iconify/icon-sets) package. Do not edit it by hand. Open issues and pull requests in [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets).

> [!NOTE]
> Iconify hides this icon set from its listings, usually because it is deprecated or replaced by a newer set. The icons still work.

## Installation

```bash
composer require iconify-set/mono-icons
```

## Usage

This package ties in seamlessly with the [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api) for rendering icons in a Laravel application. However, this package also works standalone for your personal use as needed.

Each icon is a case of the string-backed `IconifySet\MonoIcons` enum. The case value is the full Iconify icon name.

```php
use IconifySet\MonoIcons;

$icon = MonoIcons::User;

// 'mono-icons:user', the full Iconify icon name
$icon->value;

// MonoIcons::User
MonoIcons::from('mono-icons:user');

// null
MonoIcons::tryFrom('mono-icons:not-an-icon');
```

Case names are the icon names in StudlyCase: `account-check` becomes `AccountCheck`. A part of a name that starts with a digit gets a `_` in front, so `1-2-3` becomes `_1_2_3`. The names `class` and `namespace` also get a `_` in front: `_Class` and `_Namespace`. Icon aliases have their own cases, so the enum can have more cases than the icon count below.

Cases for icons that Iconify has hidden are marked `@deprecated`. They still render, but Iconify no longer lists them.

## Using it with Laravel Iconify API

This package works on its own. The enum and the JSON data need no other package.

To render these icons in a Laravel app, install it alongside [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api). That package serves Iconify icons from your Laravel app to Iconify's on-demand icon components, and renders icons inline as SVG in Blade views and PHP. It reads the icon data from this package, so your app does not need Iconify's npm icon sets. See its README for setup.

## Icon set details

| | |
|---|---|
| Iconify prefix | `mono-icons` |
| Icons | 180 |
| Deprecated icons | 0 (hidden by Iconify, still rendered) |
| Author | [Mono](https://github.com/mono-company/mono-icons) |
| License | [MIT](https://github.com/mono-company/mono-icons/blob/master/LICENSE.md) (`MIT`) |
| Upstream version | 1.3.1 |
| Grid height | 24px |
| Colors | Monotone (uses `currentColor`) |

## Included files

| Path | Contents |
|---|---|
| `src/MonoIcons.php` | The `IconifySet\MonoIcons` enum |
| `icons.json` | The full Iconify JSON for the set: icons, aliases and SVG bodies |
| `info.json` | The set's prefix and info, as in the npm package |

## License

The icons are made by [Mono](https://github.com/mono-company/mono-icons) and licensed under [MIT](https://github.com/mono-company/mono-icons/blob/master/LICENSE.md) (`MIT`). The same license applies to this package.
