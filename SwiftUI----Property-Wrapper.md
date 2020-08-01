### @state

`@State` 是一个 `Property Wrapper`，可用于描述`View`的状态。`SwiftUI`会将其存储在`View`结构之外的特殊内部存储器中。只有相关的视图可以访问它。`@State`属性的值更改后，`SwiftUI`就会立即重建`View`以尊重状态更改。


### @Binding
`@Binding` 提供对 `Value` 类型的引用

### @ObservedObject
`@ObservedObject` 来处理 `SwiftUI` 外部的数据.我们可以在多个独立的视图之间共享它，这些视图可以订阅并观察该对象的更改，并且一旦出现更改，`SwiftUI`就会重建绑定到该对象的所有视图。`SwiftUI`在`@Published`属性包装器的帮助下跟踪`ObservableObject`的更改，并且一旦标记为`@Published`的属性更改了，`SwiftUI`就会重建绑定到该`ObservableObject`对象的所有`View`。

    import Combine
    final class PodcastPlayer: ObservableObject {
        @Published private(set) var isPlaying: Bool = false

        func play() {
            isPlaying = true
        }

        func pause() {
            isPlaying = false
        }
    }

    struct EpisodesView: View {
        @ObservedObject var player: PodcastPlayer
        let episodes: [Episode]

        var body: some View {
            List {
                Button(
                    action: {
                        if self.player.isPlaying {
                            self.player.pause()
                        } else {
                            self.player.play()
                        }
                }, label: {
                        Text(player.isPlaying ? "Pause": "Play")
                    }
                )
                ForEach(episodes) { episode in
                    Text(episode.title)
                }
            }
        }
    }
**我们使用`ObservableObject`在多个视图之间共享，所以`ObservableObject`是引用类型(或者说是类)**

### @EnvironmentObject
`@EnvironmentObject`将`ObservableObject`隐式注入到`View`层结构的`Environment`中，无需通过`View`的`init`方法传递，这样就使得当前`Environment`下的所有子视图都可以访问此`ObservableObject`

`@EnvironmentObject`使用**动态成员查找功能**在环境中查找`EnvironmentObject`修饰的类实例

    class SceneDelegate: UIResponder, UIWindowSceneDelegate {

        var window: UIWindow?

        func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
            let window = UIWindow(frame: UIScreen.main.bounds)
            let episodes = [
                Episode(id: 1, title: "First episode"),
                Episode(id: 2, title: "Second episode")
            ]

            let player = PodcastPlayer()
            window.rootViewController = UIHostingController(
                rootView: EpisodesView(episodes: episodes)
                    .environmentObject(player)
            )
            self.window = window
            window.makeKeyAndVisible()
        }
    }

    struct EpisodesView: View {
        @EnvironmentObject var player: PodcastPlayer
        let episodes: [Episode]

        var body: some View {
            List {
                Button(
                    action: {
                        if self.player.isPlaying {
                            self.player.pause()
                        } else {
                            self.player.play()
                        }
                }, label: {
                        Text(player.isPlaying ? "Pause": "Play")
                    }
                )
                ForEach(episodes) { episode in
                    Text(episode.title)
                }
            }
        }
    }

### @Environment

访问系统范围的设置， 当访问的设置更改时重构`View`

    struct CalendarView: View {
        @Environment(\.calendar) var calendar: Calendar
        @Environment(\.locale) var locale: Locale
        @Environment(\.colorScheme) var colorScheme: ColorScheme

        var body: some View {
            return Text(locale.identifier)
        }
    }
