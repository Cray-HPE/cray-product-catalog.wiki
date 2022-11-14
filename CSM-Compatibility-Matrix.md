# CSM Compatibility Matrix

Use this table to determine the version of the `cray-product-catalog-update` image to use.

| CSM Version | Cray Product Catalog Update Image Version |
|-------------|-------------------------------------------|
| 0.9.x       | 0.0.9                                     |
| 1.0.x       | 1.0.17                                    |
| 1.2.x       | 1.3.1                                     |
| > 1.2.x     | 1.3.1                                     |
|             | 1.3.2 (*)                                 |
|             | 1.7.0 (**)                                |

\* cray-product-catalog-update v1.3.2 changes the default behavior of setting a product version as "active" from v1.3.1. In order to automatically set a product as active when running `cray-product-catalog-update` v1.3.2, you must set the SET_ACTIVE_VERSION environment variable to a non-empty string.

\** As of this page's writing, `cray-product-catalog-update` v1.7.0 has not been released.