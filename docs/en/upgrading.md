# Upgrading

## Introduction

After every update, publish the plugin's script again, unless your [`filament:upgrade` hook](installation.md) already does it:

```bash
php artisan filament:assets
```

Without it the browser keeps the old script, which cannot open a cheatsheet from a newer release.

The [changelog](https://github.com/aristonis/filament-shortcut-keys/blob/main/CHANGELOG.md) lists what each release changes. This page covers the changes that need something from you.

## A cheatsheet view published in 1.2 or earlier

!!! warning "Deprecated"
    Support for this view is deprecated and may be removed in a later release. If it is removed before you move, `?` will no longer open the cheatsheet in your app.

The cheatsheet now opens in Filament's own modal, follows your panel's theme and has a filter box. This affects you only if you published the plugin's views. To check, look for this file in your app:

```
resources/views/vendor/filament-shortcut-keys/overlay.blade.php
```

If the file is not there, you have nothing to do. If it is, your copy keeps working as before, but without the theme and the filter box.

To move to the new cheatsheet:

1. Keep a copy of your changes, if you made any.
2. Delete the file. Laravel then uses the plugin's own view.
3. Clear the compiled views:

    ```bash
    php artisan view:clear
    ```

4. Open a panel page and press `?`. The cheatsheet shows a search box at the top.

If you had changed only the colours, you likely need nothing more, because the cheatsheet now takes them from your panel. If you still need your own markup, publish the views again and repeat your changes in the new file. Publishing skips files that already exist, so delete the old one first:

```bash
php artisan vendor:publish --tag="filament-shortcut-keys-views"
```

In your copy, keep the modal's `id` and every `data-fsk-*` attribute, and the `fsk-group` and `fsk-row` classes. The script finds the cheatsheet, its rows and its filter box by them.

## Your own CSS for the cheatsheet

The cheatsheet's element id changed from `filament-shortcut-keys-overlay` to `filament-shortcut-keys-cheatsheet`. If your theme's CSS targets the old id, use the new one, or remove the rule if it only matched the cheatsheet to your panel's colours.

## Your own shortcuts on Shift with A or F

The table keys now include `Shift`+`A`, which selects every row on the page, and `Shift`+`F`, which opens the filters. With the default `modifiers` this changes nothing else.

It affects you only if your `modifiers` put header actions, row actions, navigation or custom bindings on `['shift']`, or on the table's own modifiers plus `shift`, such as `['alt', 'shift']` with the table on `['alt']`. In that case:

- a shortcut that had `A` or `F` automatically moves to another letter,
- a letter pinned in the overlay or saved by an admin on `A` or `F` is ignored, so choose another one.

## Changes your own code saves

If your code saves changes with `EditUserMap` or `AuthorSystemMap`, a letter outside `a` to `z`, or a target that is not written as `set:name`, now throws `InvalidMapEditException`. Before, the change was stored and did nothing. Check such input before you save it, or catch the exception. See [Managing bindings from code](custom-bindings.md#managing-bindings-from-code).

`ShortcutKeysException` is now an interface. Code that catches it needs no change. A class of your own that extends it must implement it instead.

## Your own translation of the plugin's page names

This affects you only if you translated the names of the **Keyboard shortcuts** and **Manage shortcuts** pages yourself, in a script without the letters `a` to `z`. The two pages now take their letters from their English names, so the automatic letters of other pages can change once. To keep a letter, [pin it in the overlay](configuration.md#pinning-and-disabling-shortcuts).

## Published views in a right-to-left panel

Key combinations now read from left to right, as in `Alt` `Shift` `D`. If you published the plugin's views, your copies keep the old order. Delete them to use the plugin's own, or publish them again and repeat your changes.
