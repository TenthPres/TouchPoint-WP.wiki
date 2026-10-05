tp\TouchPointWP\PostTypeCapable
===============

This is a base class for those objects that can be derived from a Post.

***

* Full name: `\tp\TouchPointWP\PostTypeCapable`
* This class implements:
  [`\tp\TouchPointWP\Interfaces\module`](tp-TouchPointWP-Interfaces-module),
  [`\tp\TouchPointWP\Interfaces\storedAsPost`](tp-TouchPointWP-Interfaces-storedAsPost),
  [`\tp\TouchPointWP\Interfaces\actionButtons`](tp-TouchPointWP-Interfaces-actionButtons)
* This class is an **Abstract class**

## Methods

### post_id

Get the Post_id.

```php
public post_id(): int
```

***

### getPost

Get the WP_Post object corresponding to the object.

```php
public getPost(bool $create = false): \WP_Post|null
```

**Parameters:**

| Parameter | Type     | Description                                                                                                                                    |
|-----------|----------|------------------------------------------------------------------------------------------------------------------------------------------------|
| `$create` | **bool** | Set true if the post should be created if it doesn't exist.  This would need to be
implemented in each module, and is not implemented in most. |

***

### fromPost

Create relevant objects from a given post

```php
public static fromPost(\WP_Post $post): ?\tp\TouchPointWP\PostTypeCapable
```

* This method is **static**.
**Parameters:**

| Parameter | Type         | Description |
|-----------|--------------|-------------|
| `$post`   | **\WP_Post** |             |

**Throws:**

- [`TouchPointWP_Exception`](tp-TouchPointWP-TouchPointWP_Exception)

***

### permalink

Get the link for the post.

```php
public permalink(): string
```

***

### notableAttributes

Get notable attributes.

```php
public notableAttributes(array|\tp\TouchPointWP\Utilities\StringableArray $exclude = []): \tp\TouchPointWP\Utilities\NotableAttributes
```

* This method is **abstract**.
**Parameters:**

| Parameter  | Type                                                  | Description                                                                              |
|------------|-------------------------------------------------------|------------------------------------------------------------------------------------------|
| `$exclude` | **array\|\tp\TouchPointWP\Utilities\StringableArray** | Attributes listed here will be excluded.  (e.g. if shown for a parent, not needed here.) |

***

### postIsType

Indicates if the given post can be instantiated as the given post type.

```php
public static postIsType(\WP_Post $post): bool
```

* This method is **static**.* This method is **abstract**.
**Parameters:**

| Parameter | Type         | Description |
|-----------|--------------|-------------|
| `$post`   | **\WP_Post** |             |

***

### postTypeMatches

Indicates if the given post type name is the post type for this class.

```php
public static postTypeMatches(string $postType): bool
```

* This method is **static**.* This method is **abstract**.
**Parameters:**

| Parameter   | Type       | Description |
|-------------|------------|-------------|
| `$postType` | **string** |             |

***

### getTouchPointId

Gets a TouchPoint item ID number, regardless of what type of object this is.

```php
public getTouchPointId(): int
```

* This method is **abstract**.
***
