關於分叉
=======


[JSDoc](https://jsdoc.app) 是好用的 JavaScript 的文件生成器。
但自從更新上 [3.5.2 版本](https://github.com/jsdoc3/jsdoc/tree/3.5.2) 後，
就棄用了 [`@memberof!`][jsdoc_tag_memberof_force] 標籤，
為得到 [`@memberof!`][jsdoc_tag_memberof_force] 標籤支持而創建此分叉。



## `@memberof!` 標籤說明


查看議題 [#561](https://github.com/jsdoc/jsdoc/issues/561),
[#651](https://github.com/jsdoc/jsdoc/issues/651)
對於棄用了 [`@memberof!`][jsdoc_tag_memberof_force] 標籤的說明，
對於其說明，
我倒認為使用 [`@typedef`](https://jsdoc.app/tags-typedef.html)
標籤比使用 [`@namespace`](https://jsdoc.app/tags-namespace.html) 標籤合理。
不過即使如此皆無法直覺使用 [`@link`](https://jsdoc.app/tags-link.html) 標籤。


**使用 `@memberof!` 標籤 : (jsdoc@3.5.1)**

```
/**
 * @module mod
 */

/**
 * A
 * prop {@link module:mod.a.b}, {@link module:mod.a.b.c}
 * @memberof module:mod.
 * @var {Object} a
 */

/**
 * B
 * @memberof! module:mod.
 * @alias a.b
 * @var {Object} a.b
 */

/**
 * C
 * @memberof! module:mod.
 * @alias a.b.c
 * @func a.b.c
 * @param {String} arguA
 */
```

**使用 `@namespace` 標籤 : (jsdoc@3.6.6)**

```
/**
 * @namespace {object} ns
 */
/**
 * C
 * @memberof ns
 * @func c
 * @param {String} arguA
 */

/**
 * A
 * @var {Object} a
 * @prop {Object} a.b
 * @prop {ns.c} a.b.c - {@link ns.c} 不是類型，使用上不合理。
 */
```

**使用 `@typedef` 標籤 : (jsdoc@3.6.6)**

```
/**
 * C
 * @typedef {Function} C
 * @param {String} arguA
 */

/**
 * A
 * @var {Object} a
 * @prop {Object} a.b
 * @prop {C} a.b.c
 */
```



## 如何修改程式


**3.5.1 版本 :**

參考 [jsdoc@3.5.5/lib/jsdoc/fs.js#L127](https://github.com/jsdoc/jsdoc/blob/3.5.5/lib/jsdoc/fs.js#L127)
來處理 `Error: EISDIR: illegal operation on a directory, copyfile '/path/to/file' -> 'out/path/to/folder'`
的錯誤問題。

**3.5.2 以上的版本 :**

回復 [jsdoc@3.5.2/lib/jsdoc/name.js#L104](https://github.com/jsdoc/jsdoc/blob/3.5.2/lib/jsdoc/name.js#L104)
程式段落的修改。




[jsdoc_tag_memberof_force]: http://usejsdoc.org/tags-memberof.html

