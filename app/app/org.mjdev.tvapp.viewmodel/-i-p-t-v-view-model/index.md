//[app](../../../index.md)/[org.mjdev.tvapp.viewmodel](../index.md)/[IPTVViewModel](index.md)

# IPTVViewModel

[androidJvm]\
class [IPTVViewModel](index.md)(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)) : BaseViewModel

## Constructors

| | |
|---|---|
| [IPTVViewModel](-i-p-t-v-view-model.md) | [androidJvm]<br>constructor(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)) |

## Properties

| Name | Summary |
|---|---|
| [dao](dao.md) | [androidJvm]<br>val [dao](dao.md): [DAO](../../org.mjdev.tvapp.database/-d-a-o/index.md) |
| [di](../-main-view-model/index.md#1708399590%2FProperties%2F-912451524) | [androidJvm]<br>open override val [di](../-main-view-model/index.md#1708399590%2FProperties%2F-912451524): DI |
| [diContext](../-main-view-model/index.md#-1174426375%2FProperties%2F-912451524) | [androidJvm]<br>open val [diContext](../-main-view-model/index.md#-1174426375%2FProperties%2F-912451524): DIContext&lt;*&gt; |
| [diTrigger](../-main-view-model/index.md#-2073331440%2FProperties%2F-912451524) | [androidJvm]<br>open val [diTrigger](../-main-view-model/index.md#-2073331440%2FProperties%2F-912451524): DITrigger? |
| [error](../-main-view-model/index.md#-1585900825%2FProperties%2F-912451524) | [androidJvm]<br>val [error](../-main-view-model/index.md#-1585900825%2FProperties%2F-912451524): MutableStateFlow&lt;[Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)?&gt; |
| [networkInfo](network-info.md) | [androidJvm]<br>val [networkInfo](network-info.md): NetworkConnectivityService |

## Functions

| Name | Summary |
|---|---|
| [addCloseable](../-main-view-model/index.md#383812252%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [addCloseable](../-main-view-model/index.md#383812252%2FFunctions%2F-912451524)(closeable: [AutoCloseable](https://developer.android.com/reference/kotlin/java/lang/AutoCloseable.html))<br>fun [addCloseable](../-main-view-model/index.md#1722490497%2FFunctions%2F-912451524)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), closeable: [AutoCloseable](https://developer.android.com/reference/kotlin/java/lang/AutoCloseable.html)) |
| [async](../-main-view-model/index.md#-200673142%2FFunctions%2F-912451524) | [androidJvm]<br>fun &lt;[T](../-main-view-model/index.md#-200673142%2FFunctions%2F-912451524)&gt; [async](../-main-view-model/index.md#-200673142%2FFunctions%2F-912451524)(block: suspend CoroutineScope.() -&gt; [T](../-main-view-model/index.md#-200673142%2FFunctions%2F-912451524)): [MutableLiveData](https://developer.android.com/reference/kotlin/androidx/lifecycle/MutableLiveData.html)&lt;[T](../-main-view-model/index.md#-200673142%2FFunctions%2F-912451524)&gt; |
| [equals](../../org.mjdev.tvapp.widget/-refresh-action/index.md#585090901%2FFunctions%2F-912451524) | [androidJvm]<br>open operator fun [equals](../../org.mjdev.tvapp.widget/-refresh-action/index.md#585090901%2FFunctions%2F-912451524)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getCloseable](../-main-view-model/index.md#1102255800%2FFunctions%2F-912451524) | [androidJvm]<br>fun &lt;[T](../-main-view-model/index.md#1102255800%2FFunctions%2F-912451524) : [AutoCloseable](https://developer.android.com/reference/kotlin/java/lang/AutoCloseable.html)&gt; [getCloseable](../-main-view-model/index.md#1102255800%2FFunctions%2F-912451524)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [T](../-main-view-model/index.md#1102255800%2FFunctions%2F-912451524)? |
| [handleError](../-main-view-model/index.md#-451859271%2FFunctions%2F-912451524) | [androidJvm]<br>fun [handleError](../-main-view-model/index.md#-451859271%2FFunctions%2F-912451524)(block: (error: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)) -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)) |
| [hashCode](../../org.mjdev.tvapp.widget/-refresh-action/index.md#1794629105%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [hashCode](../../org.mjdev.tvapp.widget/-refresh-action/index.md#1794629105%2FFunctions%2F-912451524)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [mediaItemsFor](media-items-for.md) | [androidJvm]<br>fun [mediaItemsFor](media-items-for.md)(data: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[MediaItem](https://developer.android.com/reference/kotlin/androidx/media3/common/MediaItem.html)&gt; |
| [mockDI](mock-d-i.md) | [androidJvm]<br>open override fun [mockDI](mock-d-i.md)(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)): DI |
| [postError](../-main-view-model/index.md#-1034559276%2FFunctions%2F-912451524) | [androidJvm]<br>fun [postError](../-main-view-model/index.md#-1034559276%2FFunctions%2F-912451524)(e: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)) |
| [stateInViewModel](../-main-view-model/index.md#2111298717%2FFunctions%2F-912451524) | [androidJvm]<br>fun &lt;[T](../-main-view-model/index.md#2111298717%2FFunctions%2F-912451524)&gt; Flow&lt;[T](../-main-view-model/index.md#2111298717%2FFunctions%2F-912451524)&gt;.[stateInViewModel](../-main-view-model/index.md#2111298717%2FFunctions%2F-912451524)(initial: [T](../-main-view-model/index.md#2111298717%2FFunctions%2F-912451524)): StateFlow&lt;[T](../-main-view-model/index.md#2111298717%2FFunctions%2F-912451524)&gt;<br>fun &lt;[T](../-main-view-model/index.md#2036838961%2FFunctions%2F-912451524)&gt; Flow&lt;[List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[T](../-main-view-model/index.md#2036838961%2FFunctions%2F-912451524)&gt;&gt;.[stateInViewModel](../-main-view-model/index.md#2036838961%2FFunctions%2F-912451524)(initial: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[T](../-main-view-model/index.md#2036838961%2FFunctions%2F-912451524)&gt;): StateFlow&lt;[List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[T](../-main-view-model/index.md#2036838961%2FFunctions%2F-912451524)&gt;&gt;<br>fun &lt;[K](../-main-view-model/index.md#79054941%2FFunctions%2F-912451524), [V](../-main-view-model/index.md#79054941%2FFunctions%2F-912451524)&gt; Flow&lt;[Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[K](../-main-view-model/index.md#79054941%2FFunctions%2F-912451524), [V](../-main-view-model/index.md#79054941%2FFunctions%2F-912451524)&gt;&gt;.[stateInViewModel](../-main-view-model/index.md#79054941%2FFunctions%2F-912451524)(initial: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[K](../-main-view-model/index.md#79054941%2FFunctions%2F-912451524), [V](../-main-view-model/index.md#79054941%2FFunctions%2F-912451524)&gt;): StateFlow&lt;[Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[K](../-main-view-model/index.md#79054941%2FFunctions%2F-912451524), [V](../-main-view-model/index.md#79054941%2FFunctions%2F-912451524)&gt;&gt; |
| [toString](../../org.mjdev.tvapp.widget/-refresh-action/index.md#1616463040%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [toString](../../org.mjdev.tvapp.widget/-refresh-action/index.md#1616463040%2FFunctions%2F-912451524)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
