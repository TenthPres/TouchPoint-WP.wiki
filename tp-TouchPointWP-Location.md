tp\TouchPointWP\Location
===============

A Location is generally a physical place, with an internet connection.  These likely correspond to campuses, but
don't necessarily need to.

***

* Full name: `\tp\TouchPointWP\Location`
* This class implements:
  [`\tp\TouchPointWP\Interfaces\hasGeo`](tp-TouchPointWP-Interfaces-hasGeo)

## Properties

### name

```php
public string $name
```

***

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

### radius

```php
public float $radius
```

***

### ipAddresses

```php
public array $ipAddresses
```

***

## Methods

### getLocations

Get an array of the

```php
public static getLocations(): \tp\TouchPointWP\Location[]
```

* This method is **static**.
***

### getLocationForIP

```php
public static getLocationForIP(?string $ipAddress = null): ?\tp\TouchPointWP\Location
```

* This method is **static**.
**Parameters:**

| Parameter    | Type        | Description |
|--------------|-------------|-------------|
| `$ipAddress` | **?string** |             |

***

### hasGeo

Indicates whether this particular location has lat/lng location.

```php
public hasGeo(): bool
```

***

### asGeoIFace

Returns a standardized stdObject, or null if not viable.

```php
public asGeoIFace(string $type = "unknown"): object|null
```

Return object properties are lat, lng, human, and type.

**Parameters:**

| Parameter | Type       | Description                                                   |
|-----------|------------|---------------------------------------------------------------|
| `$type`   | **string** | 'loc' for navigator location, or 'ip' for ip address location |

***

### getLocationForLatLng

Get a location that corresponds to a given lat/lng, or null if none match.

```php
public static getLocationForLatLng(float $lat, float $lng): \tp\TouchPointWP\Location|null
```

* This method is **static**.
**Parameters:**

| Parameter | Type      | Description |
|-----------|-----------|-------------|
| `$lat`    | **float** |             |
| `$lng`    | **float** |             |

***

### validateSetting

Validates and corrects the Locations settings value.

```php
public static validateSetting(string $settings): false|string
```

* This method is **static**.
**Parameters:**

| Parameter   | Type       | Description |
|-------------|------------|-------------|
| `$settings` | **string** |             |

***

### locationName

Get the name of the location.

```php
public locationName(): ?string
```

***
