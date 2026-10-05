tp\TouchPointWP\Geo
===============

A standardized set of fields for geographical information.

***

* Full name: `\tp\TouchPointWP\Geo`
* Parent class: `stdClass`

## Properties

### lat

```php
public ?float $lat
```

***

### lng

```php
public ?float $lng
```

***

### human

```php
public ?string $human
```

***

### type

```php
public ?string $type
```

***

## Methods

### __construct

```php
public __construct(?float $lat = null, ?float $lng = null, ?string $human = null, ?string $type = null): mixed
```

**Parameters:**

| Parameter | Type        | Description |
|-----------|-------------|-------------|
| `$lat`    | **?float**  |             |
| `$lng`    | **?float**  |             |
| `$human`  | **?string** |             |
| `$type`   | **?string** |             |

***

### distance

Get distance between two geographic points by lat/lng pairs.  Returns a number in miles.

```php
public static distance(float $latA, float $lngA, float $latB, float $lngB): float
```

* This method is **static**.
**Parameters:**

| Parameter | Type      | Description |
|-----------|-----------|-------------|
| `$latA`   | **float** |             |
| `$lngA`   | **float** |             |
| `$latB`   | **float** |             |
| `$lngB`   | **float** |             |

***
