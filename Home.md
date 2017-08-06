**Work in Progress**  
This WIKI is still being fleshed out. In the meantime, please refer to the documentation [here](https://github.com/Blobfolio/blob-common/blob/master/README.md).

Several classes can be found within the `\blobfolio\common` namespace. Each class represents a (hopefully) logical grouping by functionality. Some functions are available in both by-value and by-reference versions. In such cases, the namespace `\blobfolio\common\ref` is used instead.

## [Constants](https://github.com/Blobfolio/blob-common/wiki/Constants)
`\blobfolio\common\constants`  

To improve performance at scale, data like templates, lists, settings, etc., are hardcoded as public constants under this class. These properties can be accessed independently if desired, but for the most part are intended for internal use by the various blob-common functions.

## [DOM Helpers](https://github.com/Blobfolio/blob-common/wiki/DOM-Helpers)
This class contains DOM-traversal helpers. This is largely focused around making certain `\DOMDocument` and `\DOMXPath` tasks easier, but some functionality is independent of those extensions.

## [Files and Paths](https://github.com/Blobfolio/blob-common/wiki/Files-and-Paths)
`\blobfolio\common\file`  
`\blobfolio\common\ref\file`  

This class contains functions to help with filesystem tasks and path manipulation.

## [Formatting](https://github.com/Blobfolio/blob-common/blob/master/docs/FORMAT.md)
`\blobfolio\common\format`  
`\blobfolio\common\ref\format`  

This class contains functions to help (re)format data.

## [Images](https://github.com/Blobfolio/blob-common/blob/master/docs/IMAGE.md)
`\blobfolio\common\image`

This class contains various SVG and WebP helpers.

## MIME Types and File Extensions
`\blobfolio\common\mime`  

This class is an alias for `\blobfolio\mimes\mimes`. For more information, refer to the [blob-mimes](https://github.com/Blobfolio/blob-mimes) project.

## [Multi-Byte Wrappers](https://github.com/Blobfolio/blob-common/blob/master/docs/MB.md)
`\blobfolio\common\mb`  
`\blobfolio\common\ref\mb`

This class contains various multi-byte versions of native PHP functions. This is largely focused on extending and improving functionality provided by the `mbstring` extension.

## [Sanitizing and Validation](https://github.com/Blobfolio/blob-common/blob/master/docs/SANITIZE.md)
`\blobfolio\common\sanitize`  
`\blobfolio\common\ref\sanitize`

This class contains functionality for validating and sanitizing various types of data such as email addresses, credit card numbers, phone numbers, etc.

## [Typecasting](https://github.com/Blobfolio/blob-common/blob/master/docs/CAST.md)
`\blobfolio\common\cast`  
`\blobfolio\common\ref\cast`

This class contains robust type-conversion functionality. These methods are less performant than native operations like `$foo = (int) $foo`, but are more intelligent and less likely to explode when passed wacky values.

## [Other](https://github.com/Blobfolio/blob-common/blob/master/docs/DATA.md)
`\blobfolio\common\data`

This class contains miscellaneous functionality, mostly related to data manipulation.