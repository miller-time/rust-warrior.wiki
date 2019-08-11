### Ruby Warrior

The game is played the same way that the initial files are generated: by running the `rubywarrior` command.

[`game.rb`](https://github.com/ryanb/ruby-warrior/blob/master/lib/ruby_warrior/game.rb)

We start in `start`, of course. 

### Rust Warrior

Unlike Ruby Warrior, there is not a **binary** that is provided that runs the game. Instead, the provided `rust-warrior` binary only generates the project. The game engine is imported as a **library** in the generated project. The starter player code:

```rust
use rust_warrior::{{Game, Player, Warrior}};

#[derive(Default)]
pub struct Russell;

impl Player for Russell {{
    fn play_turn(&mut self, warrior: &mut Warrior) {{}}
}}

fn main() {{
    let player = Russell::default();
    Game::play(player);
}}
```

Note the imports:

* [`Game`][game] - the entry point to the game engine
* [`Player`][player] - the trait the player must implement
* [`Warrior`][warrior] - the interface the player gets to interact with

[game]: https://docs.rs/rust-warrior/latest/rust_warrior/game/struct.Game.html
[player]: https://docs.rs/rust-warrior/latest/rust_warrior/player/trait.Player.html
[warrior]: https://docs.rs/rust-warrior/latest/rust_warrior/warrior/struct.Warrior.html