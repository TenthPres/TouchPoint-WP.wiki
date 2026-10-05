tp\TouchPointWP\Involvement_PostTypeSettings
===============

Contains the settings for a single Involvement Post Type.  This is instantiated as an array of these objects.

***

* Full name: `\tp\TouchPointWP\Involvement_PostTypeSettings`

## Constants

| Constant           | Visibility | Type | Value  |
|--------------------|------------|------|--------|
| `POST_TYPE_PREFIX` | public     |      | "inv_" |

## Methods

### instance

```php
final public static instance(): \tp\TouchPointWP\Involvement_PostTypeSettings[]
```

* This method is **static**.* This method is **final**.
***

### __construct

```php
public __construct(object $o): mixed
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$o`      | **object** |             |

***

### getAllDivs

Get a list of all division IDs that are being imported by all types.

```php
public static getAllDivs(): int[]
```

* This method is **static**.
***

### postTypeWithPrefix

Get the Post Type for use with WordPress functions

```php
public postTypeWithPrefix(): string
```

***

### postTypeWithoutPrefix

Get the Post Type without the hook prefix.

```php
public postTypeWithoutPrefix(): string
```

***

### __get

```php
public __get(mixed $what): mixed
```

**Parameters:**

| Parameter | Type      | Description |
|-----------|-----------|-------------|
| `$what`   | **mixed** |             |

***

### getPostTypes

Gets an array of the postType strings.

```php
final public static getPostTypes(): string[]
```

* This method is **static**.* This method is **final**.
***

### getPostTypesWithGeoEnabled

Gets an array of the postType strings for post type that use Geo.

```php
final public static getPostTypesWithGeoEnabled(): string[]
```

* This method is **static**.* This method is **final**.
***

### getForInvType

Gets the Involvement Post Type Settings object for a given inv type.

```php
public static getForInvType(string $postType): \tp\TouchPointWP\Involvement_PostTypeSettings|null
```

* This method is **static**.
**Parameters:**

| Parameter   | Type       | Description |
|-------------|------------|-------------|
| `$postType` | **string** |             |

***

### validateNewSettings

```php
public static validateNewSettings(string $new): string
```

* This method is **static**.
**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$new`    | **string** |             |

***

### leaderTypeInts

Get the leader member types, as an array of ints

```php
public leaderTypeInts(): int[]
```

***

### hostTypeInts

Get the host member types, as an array of ints.  Will be null if useGeo is false.

```php
public hostTypeInts(): ?int[]
```

***
