# Architecture

Musicott is the desktop GUI layer of a three-project ecosystem. It boots Spring Boot in
non-web mode, renders its UI with JavaFX, and delegates all domain and persistence work
to two libraries maintained alongside it.

See the [Glossary](Glossary) for the meaning of terms used on this page.

## The three-project ecosystem

![Architecture overview](images/architecture-overview.svg)

| Project | Role |
|---|---|
| **[lirp](https://github.com/octaviospain/lirp)** | Lightweight Reactive Persistence — event-sourced repositories that serialize to JSON and SQLite. |
| **[music-commons](https://github.com/octaviospain/music-commons)** | Persistence-agnostic music domain: audio items, playlists, artists, waveforms, and their JavaFX-observable wrappers. |
| **Musicott** | This project — the JavaFX desktop app: views, services, events, and Spring/JavaFX wiring. |

Audio library state lives in a local **SQLite** database (`audioItems.db`) for fast import
and startup at large library sizes; playlists and the waveform cache are kept as plain
**JSON** files. All three are stored under `~/.config/musicott/`.

## Spring Boot + JavaFX integration

Spring provides dependency injection and configuration; JavaFX provides the GUI. The two
are bridged by [`javafx-weaver-spring`](https://github.com/rgielen/javafx-weaver): FXML
controllers are annotated `@Controller` and `@FxmlView`, and FxWeaver resolves each FXML
file while injecting Spring dependencies into its controller.

## Event-driven communication

Components do not hold direct references to one another. Instead they publish and subscribe
to Spring `ApplicationEvent`s through the `ApplicationEventPublisher`. A controller publishes
an event (for example, a play request); listeners annotated with `@EventListener` react to it.

![Event-driven communication](images/event-flow.svg)

## Startup lifecycle

On launch a branded splash window appears immediately, while Spring Boot and the library
load run on a background thread. Once the main scene is built, the splash fades out and the
main window is shown — with an 800 ms minimum display gate so the splash never merely flickers.

![Startup lifecycle](images/startup-lifecycle.svg)

## Related pages

- [Install](Install) — how to get and run the app
- [Import](Import) — how music enters the library
- [Browsing](Browsing) — how the library is presented
