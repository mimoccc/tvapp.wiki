//[tvlib](../../../index.md)/[org.mjdev.tvlib.extensions](../index.md)/[KodeinExt](index.md)

# KodeinExt

[androidJvm]\
object [KodeinExt](index.md)

## Types

| Name | Summary |
|---|---|
| [ComposableDILazyDelegate](-composable-d-i-lazy-delegate/index.md) | [androidJvm]<br>class [ComposableDILazyDelegate](-composable-d-i-lazy-delegate/index.md)&lt;[V](-composable-d-i-lazy-delegate/index.md)&gt;(base: LazyDelegate&lt;[V](-composable-d-i-lazy-delegate/index.md)&gt;) : LazyDelegate&lt;[V](-composable-d-i-lazy-delegate/index.md)&gt; |

## Functions

| Name | Summary |
|---|---|
| [equals](../../org.mjdev.tvlib.webscrapper.select/-element-not-found-exception/index.md#585090901%2FFunctions%2F-1596939238) | [androidJvm]<br>open operator fun [equals](../../org.mjdev.tvlib.webscrapper.select/-element-not-found-exception/index.md#585090901%2FFunctions%2F-1596939238)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [hashCode](../../org.mjdev.tvlib.webscrapper.select/-element-not-found-exception/index.md#1794629105%2FFunctions%2F-1596939238) | [androidJvm]<br>open fun [hashCode](../../org.mjdev.tvlib.webscrapper.select/-element-not-found-exception/index.md#1794629105%2FFunctions%2F-1596939238)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [localDI](local-d-i.md) | [androidJvm]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>fun [localDI](local-d-i.md)(initializer: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; DI? = { null }): DI |
| [rememberDI](remember-d-i.md) | [androidJvm]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>inline fun &lt;[T](remember-d-i.md) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; [rememberDI](remember-d-i.md)(noinline initializer: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; DI? = { null }, crossinline block: @[DisallowComposableCalls](https://developer.android.com/reference/kotlin/androidx/compose/runtime/DisallowComposableCalls.html)DI.() -&gt; LazyDelegate&lt;[T](remember-d-i.md)&gt;): LazyDelegate&lt;[T](remember-d-i.md)&gt; |
| [rememberInstance](remember-instance.md) | [androidJvm]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>inline fun &lt;[T](remember-instance.md) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; [rememberInstance](remember-instance.md)(tag: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)? = null, noinline initializer: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; DI? = { null }): LazyDelegate&lt;[T](remember-instance.md)&gt; |
| [toString](../../org.mjdev.tvlib.webscrapper.select/-element-not-found-exception/index.md#1616463040%2FFunctions%2F-1596939238) | [androidJvm]<br>open fun [toString](../../org.mjdev.tvlib.webscrapper.select/-element-not-found-exception/index.md#1616463040%2FFunctions%2F-1596939238)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
