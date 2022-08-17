## Official docs
- [The Rust Programming Language book](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Rust Cookbook](https://rust-lang-nursery.github.io/rust-cookbook/)
- https://github.com/rust-lang/rustlings/
- [The Rust Performance Book](https://nnethercote.github.io/perf-book/)

## Articles
- [Rust Modules](https://imfeld.dev/notes/rust_modules)
- [Rust Resources](https://imfeld.dev/notes/rust_resources)
- [Rust Macros](https://imfeld.dev/notes/rust_macros)
- Error Handling
  - [Rust Error Handling](https://imfeld.dev/notes/rust_error_handling)
  - [The simplest guide to error handling in Rust](https://kerkour.com/rust-error-handling)
- Binary size
  - [How to minimize Rust binary size](https://github.com/johnthagen/min-sized-rust)
  - [Optimizing the size of your Rust binaries](https://kerkour.com/optimize-rust-binary-size)
  - https://ferrous-systems.com/blog/defmt/#binary-size
- [Collection macros](https://stackoverflow.com/questions/27582739/how-do-i-create-a-hashmap-literal)
- Lifecycle
  - [Smart pointers: The secret to write clean Rust code](https://kerkour.com/rust-avoid-lifetimes)
    - Lifetime annotations, Smart pointers (Rc, Arc)
    - https://kerkour.com/life-is-short-rust-borrow-checker
- Async
  - [Async Rust: Cooperative vs Preemptive scheduling](https://kerkour.com/cooperative-vs-preemptive-scheduling)
  - [Async Rust: What is a runtime? Here is how tokio works under the hood](https://kerkour.com/rust-async-await-what-is-a-runtime)
- [The 9 indispensable features to learn for the new Rust programmer](https://kerkour.com/indispensable-rust-features-to-learn)
- [What is the difference between iter and into_iter?](https://stackoverflow.com/questions/34733811/what-is-the-difference-between-iter-and-into-iter)
- [Bugs that the Rust compiler catches for you](https://kerkour.com/bugs-rust-compiler-helps-prevent)
- [Testing and building your Rust project with GitHub Actions](https://kerkour.com/rust-github-actions-ci-cd)
- Why not Rust
  - https://matklad.github.io/2020/09/20/why-not-rust.html
  - https://kerkour.com/why-not-rust
  - [What a better Rust would look like](https://kerkour.com/what-a-better-rust-would-look-like)
- https://www.rustadventure.dev/
- [Introduction to Rust generics [1/2]: Traits](https://kerkour.com/rust-generics-traits)
- [Introduction to Rust generics [2/2]: Trait Objects (Static vs Dynamic dispatch)](https://kerkour.com/rust-generics-trait-objects)
- [Bugs that the Rust compiler catches for you](https://kerkour.com/bugs-rust-compiler-helps-prevent)
- [What a better Rust would look like](https://kerkour.com/what-a-better-rust-would-look-like)
- [Rust's fearless concurrency in practice](https://kerkour.com/rust-fearless-concurrency)
- [Cross-compilation in Rust](https://kerkour.com/rust-cross-compilation)
- [Functional Programming in Rust](https://kerkour.com/rust-functional-programming)

## Web
- [Which Rust web framework to choose in 2022 (with code examples)](https://kerkour.com/rust-web-framework-2022)
- [Building a web application with Rust and WebAssembly](https://kerkour.com/web-application-with-rust-and-webassembly)

## GraphQL
- async-graphql
  - [Async-graphql Book](https://async-graphql.github.io/async-graphql/en/index.html)
  - Async GraphQL with Rust
    - async-graphql, tokio, warp, SeaORM, Oso (auth)
    - [Part One](https://konkle.us/async-graphql-rust-1-introduction/)
    - [Part Two](https://konkle.us/async-graphql-with-rust-part-two/)
    - [Part Three](https://konkle.us/async-graphql-with-rust-part-three/)
- juniper
  - https://graphql-rust.github.io/
  - [How to create a GraphQL server in Rust](https://blog.logrocket.com/how-to-create-a-graphql-server-in-rust/)
    - tokio, warp, tokio-postgres
  - [How to Build Powerful GraphQL Servers with Rust](https://www.freecodecamp.org/news/building-powerful-graphql-servers-with-rust/)
    - diesel, actix-web
- client
  - https://cynic-rs.dev/

## Embedded / IoT
- [The Embedded Rust Book](https://docs.rust-embedded.org/book/)
- [A Freestanding Rust Binary](https://os.phil-opp.com/freestanding-rust-binary/)
- ATmega328p
  - [The AVR-Rust Guidebook](https://book.avr-rust.com/)
  - [Compiling Rust for the Arduino Nano Every](https://snowgoons.ro/posts/2020-11-11-compiling-rust-for-arduino-nano-every-part-one/)
  - [How to run Rust on Arduino Uno](https://dev.to/creativcoder/how-to-run-rust-on-arduino-uno-40c0)
  - https://github.com/avr-rust/ruduino
  - https://github.com/avr-rust/blink
  - https://docs.rs/avrd/0.1.2/avrd/
    - https://docs.rs/avrd/0.1.2/avrd/atmega328/index.html
  - https://github.com/Rahix/avr-hal
- RP2040 / Raspberry Pi Pico
  - https://github.com/rp-rs/rp-hal
  - https://github.com/rp-rs/pio-rs
  - https://github.com/rp-rs/rp2040-project-template
  - `rustup target install thumbv6m-none-eabi`
  - [Rust Runs on Everything, Including the Raspberry Pi Pico | Adventures in Embedded Rust Programming](https://www.youtube.com/watch?v=Yi0WRF5WPFw)
  - [pinout](https://pico.pinout.xyz/)
  - [datasheet](https://datasheets.raspberrypi.com/pico/pico-datasheet.pdf)
- [ESP 8266 / 32](https://www.espressif.com/en/products/modules)
  - https://github.com/esp-rs
  - https://mabez.dev/blog/posts/esp-rust-ecosystem/
  - https://github.com/esp-rs/esp8266-hal
  - https://github.com/esp-rs/esp-hal
  - https://github.com/esp-rs/esp-wifi
  - [Rust on ESP32](https://kerkour.com/rust-on-esp32)
  - [How to compile Rust and LLVM for ESP32 on a Raspberry Pi (aarch64)](https://kerkour.com/compile-rust-for-esp32-xtensa-on-raspberry-pi-aarch64)
  - https://github.com/ivmarkov/rust-esp32-std-demo
- STM32
  - [Rust on an STM32 microcontroller](https://medium.com/digitalfrontiers/rust-on-a-stm32-microcontroller-90fac16f6342)
  - [Rust on STM32: Getting started](https://jonathanklimt.de/electronics/programming/embedded-rust/rust-on-stm32-2/)
  - https://docs.rs/stm32-hal2/latest/stm32_hal2/
  - https://github.com/stm32-rs/stm32-rs
- nRF52840
  - [Getting Started with the nRF52840 in Rust](https://nitschinger.at/Getting-Started-with-the-nRF52840-in-Rust/)
- MQTT
  - https://github.com/eclipse/paho.mqtt.rust
  - https://docs.rs/paho-mqtt/latest/paho_mqtt/
  - https://docs.rs/mosquitto-client/latest/mosquitto_client/
  - https://www.reddit.com/r/rust/comments/g2c75e/which_mqtt_rust_library_do_you_recommend/
  - https://github.com/00imvj00/mqttrs
  - https://github.com/bytebeamio/rumqtt
  - https://www.emqx.com/en/blog/how-to-use-mqtt-in-rust
- devices
  - ssd1306
    - https://github.com/rp-rs/rp-hal/blob/main/boards/rp-pico/examples/pico_i2c_oled_display_ssd1306.rs
    - https://docs.rs/ssd1306/latest/ssd1306/
    - https://github.com/jamwaffles/ssd1306
  - ssd1327 (Waveshare 1.5inch OLED)
    - https://www.waveshare.com/wiki/1.5inch_OLED_Module
    - [Writing an embedded display driver in Rust](https://nitschinger.at/Writing-an-embedded-display-driver-in-Rust/)
    - https://github.com/daschl/ssd1327

## Games
- https://bevyengine.org/
  - [Unofficial Bevy Cheat Book](https://bevy-cheatbook.github.io/)
  - https://github.com/NiklasEi/bevy_game_template
  - https://github.com/NiklasEi/bevy_kira_audio
  - https://github.com/NiklasEi/bevy_asset_loader
  - https://github.com/StarArawn/bevy_ecs_tilemap
  - https://github.com/Trouv/bevy_ecs_ldtk
  - https://github.com/iyesgames/iyes_loopless
    - https://github.com/bevyengine/rfcs/pull/45
  - https://rapier.rs/
  - https://github.com/jakobhellermann/bevy-inspector-egui
  - Tutorials
    - [Bevy Minesweeper](https://dev.to/qongzi/bevy-minesweeper-introduction-4l7f)
    - [Making Games in Rust - Part 1 - Bevy and ECS](https://dev.to/sbelzile/rust-platformer-part-1-bevy-and-ecs-2pci)
      - https://github.com/belzile/platformer
    - [Creating a Snake Clone in Rust, with Bevy](https://mbuffett.com/posts/bevy-snake-tutorial/)
    - [How to supercharge your web with 3D capabilities by using Rust and Bevy](https://www.barrage.net/blog/technology/how-to-supercharge-your-web-with-3d-capabilities-by)
- Tools / Assets
  - https://ldtk.io/ - 2d level editor
  - https://www.kenney.nl/assets
  - https://itch.io/game-assets
  - https://game-icons.net/
    - https://cheekyinkling.itch.io/shikashis-fantasy-icons-pack
  - https://freesound.org/browse/
  - https://opengameart.org/

## Cargo
- https://github.com/rust-lang/rust-clippy - linter (built in)
- https://github.com/watchexec/cargo-watch
- https://github.com/kbknapp/cargo-outdated
- https://github.com/rustsec/rustsec
  - cargo-audit
- https://github.com/RazrFalcon/cargo-bloat - Find out what takes most of the space in your executable
- https://github.com/killercup/cargo-edit - Add `rm`, `upgrade`, and `set-version`

## Crates
- [clap](https://crates.io/crates/clap) (command line argument parser)
- [hotwatch](https://crates.io/crates/hotwatch) - watching and handling file changes
- [itertools](https://docs.rs/itertools/latest/itertools/)
- [tokio_util](https://docs.rs/tokio-util/latest/tokio_util/)
- [nom](https://docs.rs/nom/latest/nom/) - build parser
- https://github.com/georust - A collection of geospatial tools and libraries written in Rust

## Examples
- [A fast port scanner in 100 lines of Rust](https://kerkour.com/rust-fast-port-scanner)
- [Default environment variables in Rust](https://kerkour.com/rust-default-environment-variables)
- [4 ways to read a file in Rust](https://kerkour.com/rust-read-file)
- [Background jobs in Rust](https://kerkour.com/rust-background-jobs)
- [Building a crawler in Rust: Design and Associated Types](https://kerkour.com/rust-crawler-associated-types)