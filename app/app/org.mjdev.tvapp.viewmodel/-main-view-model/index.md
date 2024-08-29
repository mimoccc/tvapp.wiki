//[app](../../../index.md)/[org.mjdev.tvapp.viewmodel](../index.md)/[MainViewModel](index.md)

# MainViewModel

[androidJvm]\
class [MainViewModel](index.md)(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)) : BaseViewModel

## Constructors

| | |
|---|---|
| [MainViewModel](-main-view-model.md) | [androidJvm]<br>constructor(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)) |

## Properties

| Name | Summary |
|---|---|
| [countryList](country-list.md) | [androidJvm]<br>val [countryList](country-list.md): StateFlow&lt;[List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Country](../../org.mjdev.tvapp.data.local/-country/index.md)&gt;&gt; |
| [dao](dao.md) | [androidJvm]<br>val [dao](dao.md): [DAO](../../org.mjdev.tvapp.database/-d-a-o/index.md) |
| [di](index.md#1708399590%2FProperties%2F-912451524) | [androidJvm]<br>open override val [di](index.md#1708399590%2FProperties%2F-912451524): DI |
| [diContext](index.md#-1174426375%2FProperties%2F-912451524) | [androidJvm]<br>open val [diContext](index.md#-1174426375%2FProperties%2F-912451524): DIContext&lt;*&gt; |
| [diTrigger](index.md#-2073331440%2FProperties%2F-912451524) | [androidJvm]<br>open val [diTrigger](index.md#-2073331440%2FProperties%2F-912451524): DITrigger? |
| [error](index.md#-1585900825%2FProperties%2F-912451524) | [androidJvm]<br>val [error](index.md#-1585900825%2FProperties%2F-912451524): MutableStateFlow&lt;[Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)?&gt; |
| [featuredMovieList](featured-movie-list.md) | [androidJvm]<br>val [featuredMovieList](featured-movie-list.md): StateFlow&lt;[List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;&gt; |
| [localAudioCursor](local-audio-cursor.md) | [androidJvm]<br>val [localAudioCursor](local-audio-cursor.md): AudioCursor |
| [localPhotoCursor](local-photo-cursor.md) | [androidJvm]<br>val [localPhotoCursor](local-photo-cursor.md): PhotoCursor |
| [localVideoCursor](local-video-cursor.md) | [androidJvm]<br>val [localVideoCursor](local-video-cursor.md): VideoCursor |
| [messages](messages.md) | [androidJvm]<br>val [messages](messages.md): StateFlow&lt;[List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Message](../../org.mjdev.tvapp.data.local/-message/index.md)&gt;&gt; |
| [movieList](movie-list.md) | [androidJvm]<br>val [movieList](movie-list.md): StateFlow&lt;[Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Media](../../org.mjdev.tvapp.data.local/-media/index.md)&gt;&gt;&gt; |

## Functions

| Name | Summary |
|---|---|
| [addCloseable](index.md#383812252%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [addCloseable](index.md#383812252%2FFunctions%2F-912451524)(closeable: [AutoCloseable](https://developer.android.com/reference/kotlin/java/lang/AutoCloseable.html))<br>fun [addCloseable](index.md#1722490497%2FFunctions%2F-912451524)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), closeable: [AutoCloseable](https://developer.android.com/reference/kotlin/java/lang/AutoCloseable.html)) |
| [async](index.md#-200673142%2FFunctions%2F-912451524) | [androidJvm]<br>fun &lt;[T](index.md#-200673142%2FFunctions%2F-912451524)&gt; [async](index.md#-200673142%2FFunctions%2F-912451524)(block: suspend CoroutineScope.() -&gt; [T](index.md#-200673142%2FFunctions%2F-912451524)): [MutableLiveData](https://developer.android.com/reference/kotlin/androidx/lifecycle/MutableLiveData.html)&lt;[T](index.md#-200673142%2FFunctions%2F-912451524)&gt; |
| [equals](../../org.mjdev.tvapp.widget/-refresh-action/index.md#585090901%2FFunctions%2F-912451524) | [androidJvm]<br>open operator fun [equals](../../org.mjdev.tvapp.widget/-refresh-action/index.md#585090901%2FFunctions%2F-912451524)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getCloseable](index.md#1102255800%2FFunctions%2F-912451524) | [androidJvm]<br>fun &lt;[T](index.md#1102255800%2FFunctions%2F-912451524) : [AutoCloseable](https://developer.android.com/reference/kotlin/java/lang/AutoCloseable.html)&gt; [getCloseable](index.md#1102255800%2FFunctions%2F-912451524)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [T](index.md#1102255800%2FFunctions%2F-912451524)? |
| [handleError](index.md#-451859271%2FFunctions%2F-912451524) | [androidJvm]<br>fun [handleError](index.md#-451859271%2FFunctions%2F-912451524)(block: (error: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)) -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)) |
| [hashCode](../../org.mjdev.tvapp.widget/-refresh-action/index.md#1794629105%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [hashCode](../../org.mjdev.tvapp.widget/-refresh-action/index.md#1794629105%2FFunctions%2F-912451524)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [mockDI](mock-d-i.md) | [androidJvm]<br>open override fun [mockDI](mock-d-i.md)(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)): DI |
| [postError](index.md#-1034559276%2FFunctions%2F-912451524) | [androidJvm]<br>fun [postError](index.md#-1034559276%2FFunctions%2F-912451524)(e: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)) |
| [stateInViewModel](index.md#2111298717%2FFunctions%2F-912451524) | [androidJvm]<br>fun &lt;[T](index.md#2111298717%2FFunctions%2F-912451524)&gt; Flow&lt;[T](index.md#2111298717%2FFunctions%2F-912451524)&gt;.[stateInViewModel](index.md#2111298717%2FFunctions%2F-912451524)(initial: [T](index.md#2111298717%2FFunctions%2F-912451524)): StateFlow&lt;[T](index.md#2111298717%2FFunctions%2F-912451524)&gt;<br>fun &lt;[T](index.md#2036838961%2FFunctions%2F-912451524)&gt; Flow&lt;[List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[T](index.md#2036838961%2FFunctions%2F-912451524)&gt;&gt;.[stateInViewModel](index.md#2036838961%2FFunctions%2F-912451524)(initial: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[T](index.md#2036838961%2FFunctions%2F-912451524)&gt;): StateFlow&lt;[List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[T](index.md#2036838961%2FFunctions%2F-912451524)&gt;&gt;<br>fun &lt;[K](index.md#79054941%2FFunctions%2F-912451524), [V](index.md#79054941%2FFunctions%2F-912451524)&gt; Flow&lt;[Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[K](index.md#79054941%2FFunctions%2F-912451524), [V](index.md#79054941%2FFunctions%2F-912451524)&gt;&gt;.[stateInViewModel](index.md#79054941%2FFunctions%2F-912451524)(initial: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[K](index.md#79054941%2FFunctions%2F-912451524), [V](index.md#79054941%2FFunctions%2F-912451524)&gt;): StateFlow&lt;[Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[K](index.md#79054941%2FFunctions%2F-912451524), [V](index.md#79054941%2FFunctions%2F-912451524)&gt;&gt; |
| [toString](../../org.mjdev.tvapp.widget/-refresh-action/index.md#1616463040%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [toString](../../org.mjdev.tvapp.widget/-refresh-action/index.md#1616463040%2FFunctions%2F-912451524)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
