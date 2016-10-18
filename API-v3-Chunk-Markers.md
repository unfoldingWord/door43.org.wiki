Chunks markers define how a book is to be chunked (that is, divided) according to a particular versification system.

## Location

Chunk markers are available in the [Resource Catalog](https://github.com/unfoldingWord-dev/door43.org/wiki/API-v3-Resource-Catalog-Endpoint#content).

## Structure

Chunks are defined according to versification systems and are grouped accordingly
```
{
  "some-versification-system-id": [
    {
      "chapter": 1,
      "first_verses": [1, 5, 8, 11, 13, 17, 20, 24, 28, 32, 34, 38, 41, 43, 46, 49, 51]
    },
    {
      "chapter": 2,
      "first_verses": [1, 3, 5, 9, 13, 16, 18, 21, 23, 25, 29, 34, 36, 39, 42, 45, 48, 50, 52, 54]
    },
    {
      "chapter": 3,
      "first_verses": [1, 4, 6, 10, 13, 15, 17, 19, 22]
    },
    {
      "chapter": 4,
      "first_verses": [1, 3, 5, 9, 11, 13, 17, 19, 21, 24, 27, 29, 32, 34, 39, 42]
    }
  ],
  "another-versification-system-id": [...]
}
```

## Definition

* the `versification-system-id` matches the slug stored in the [Resource Container manifest](http://resource-container.readthedocs.io/en/latest/manifest.html) as well as the label defined in the [Resource Catalog](https://github.com/unfoldingWord-dev/door43.org/wiki/API-v3-Resource-Catalog-Endpoint#content).

* `first_verses` indicates the start of chunks in the given chapter. Chunks will include the subsequent verses up to but not including the next first verse.