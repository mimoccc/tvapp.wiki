//[tvlib](../../../index.md)/[org.mjdev.tvlib.extensions](../index.md)/[KodeinExt](index.md)/[rememberDI](remember-d-i.md)

# rememberDI

[androidJvm]\

@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)

inline fun &lt;[T](remember-d-i.md) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; [rememberDI](remember-d-i.md)(noinline initializer: @[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)() -&gt; DI? = { null }, crossinline block: @[DisallowComposableCalls](https://developer.android.com/reference/kotlin/androidx/compose/runtime/DisallowComposableCalls.html)DI.() -&gt; LazyDelegate&lt;[T](remember-d-i.md)&gt;): LazyDelegate&lt;[T](remember-d-i.md)&gt;
