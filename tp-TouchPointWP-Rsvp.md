tp\TouchPointWP\Rsvp
===============

This class provides the RSVP functionality for Meetings.

***

* Full name: `\tp\TouchPointWP\Rsvp`
* **Warning:** this class is **deprecated**. This means that this class will likely be removed in a future version.
* This class implements:
  [`\tp\TouchPointWP\Interfaces\module`](tp-TouchPointWP-Interfaces-module)
* This class is an **Abstract class**

## Constants

| Constant    | Visibility | Type | Value                                                    |
|-------------|------------|------|----------------------------------------------------------|
| `SHORTCODE` | public     |      | \tp\TouchPointWP\TouchPointWP::SHORTCODE_PREFIX . "RSVP" |

## Methods

### load

Loads the module and initializes the other actions.

```php
public static load(): bool
```

* This method is **static**.
***

### init

Register stuff

```php
public static init(): void
```

* This method is **static**.
***

### shortcode

```php
public static shortcode(array $params, string $content): string
```

* This method is **static**.
**Parameters:**

| Parameter  | Type       | Description |
|------------|------------|-------------|
| `$params`  | **array**  |             |
| `$content` | **string** |             |

***
