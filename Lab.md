# Part 2

<img align="left" width="300" src="./rust-logo-rm.png"/>

&nbsp; 

We're going to build a command line application to browse the Devoxx Conference Schedule! We will use the [tui-rs](https://github.com/fdehau/tui-rs) crate for the user interface and [reqwest](https://docs.rs/reqwest/0.9.18/reqwest/), an HTTP client to call the schedule API.

&nbsp; 

&nbsp; 

## Section 0 - Starter for 10

Clone the [rust-for-java-developers](https://github.com/andyrbell/rust-for-java-developers) repository, if you haven't already done so.

```bash
git clone git@github.com:andyrbell/rust-for-java-developers.git
```

Open the project in your favourite Rust-supporting IDE - we're using the [IntelliJ Rust](https://intellij-rust.github.io/) plugin but [others options](https://github.com/rust-unofficial/awesome-rust#ides) are available.

  👀 Take a quick look at the project layout. Here's an overview:

```bash
├── Cargo.toml                        # (1)
├── devoxx-data
│   ├── friday.json
│   ├── monday.json
│   ├── talks.txt
│   ├── thursday.json
│   ├── tuesday.json
│   └── wednesday.json
└── src
    ├── devoxx
    │   ├── model.rs                  # (2)
    │   └── mod.rs                    # (3)
    ├── main.rs
    └── ui
        ├── app.rs                    # (4)
        ├── mod.rs
        ├── screen.rs                 # (5)
        └── util
            ├── event.rs
            └── mod.rs
```
  👀 The numbered files are the main ones we'll be working with. Don't worry too much about the others.  
  👀 The `Cargo.toml` file defines the metadata for our package, including its dependencies.  
  👀 The `devoxx-data` directory has some json and text files containing schedule data.  
  👀 `src/main.rs` is the root of our crate and therefore the entry point for the app. It pulls in the `devoxx` and `ui` modules, defined in `src/devoxx/mod.rs` and `src/ui/mod.rs`, respectively, which themselves pull other modules to form the following module tree:  

```bash
crate
 ├── devoxx                   # the service to provide schedule data
 │   └── model                # the domain model for the Devoxx service
 └── ui
     ├── app                  # the state and logic for the app
     ├── screen               # the screen rendering logic
     └── util
         └── event            # processes keyboard events
```
  👀 The run loop can be found in `src/ui/screen.rs`, which renders the UI, handles any keyboard events, updates the app state in `src/ui/app.rs` if necessary then repeats.  

## Section 1 - Reading file data

🦀 Implement a function in the `devoxx` module (`src/devoxx/mod.rs`) to read in data from `./devoxx-data/talks.txt` 

 - Find the `read_talks()` function with signature `pub fn read_talks() -> Result<Vec<String>, failure::Error>` and get coding.
 - [`fs::read_to_string`](https://doc.rust-lang.org/std/fs/fn.read_to_string.html) will help!
 - Split the String into lines using `.lines()`
 - This will give string slices so you'll need to map to a `String`
 - `collect` to a `Vec`

The `test_read_talks()` test function will help prove you're winning. You can run it from your IDE or from the command-line as follows:
 
```bash
cargo test devoxx::tests::test_read_talks
```

## Section 2 - Structured data

🦀 Convert each line read in from `talks.txt` into a `Talk` struct

 👀 Look at the `Talk` struct in `src/devoxx/model.rs`. Note the implementation of the `Default` trait. That could come in handy with the [Struct Update Syntax](https://doc.rust-lang.org/book/ch05-01-defining-structs.html#creating-instances-from-other-instances-with-struct-update-syntax).  

- Find the `get_talks()` function in the devoxx module and implement it as follows:

```rust
pub fn get_talks() -> Result<Vec<Talk>, failure::Error> {
    Ok(read_talks()?.iter().map(to_talk).collect())
}
```

- Now implement the `to_talk` function 
  - Think about the signature, what should it be? 

  <details>
  <summary>Answer</summary>
  
  ```rust
    fn to_talk(s :&String) -> Talk {
    	unimplemented!();
    }

  ```
</details>

  - The data only has a `talk_title` and `from_date` so populate those fields and `Default` the rest somehow.
  - The DateTime struct adheres to the `FromStr` trait, this method is key [DateTime::from_str(...)](https://docs.rs/chrono/0.4.9/chrono/struct.DateTime.html#impl-FromStr). You will need to import the trait with `use std::str::FromStr;` to make use of it.

The `test_structured_data()` test will help prove you're on the right track. Remove the `#[ignore]` attribute from the test before running it.

```bash
cargo test devoxx::tests::test_structured_data
```

## Section 3 - Beef up your crates 

<img style="float: right;" align="right" width="150" src="./crate.png"/>

🦀 Add the following dependencies to your project in `Cargo.toml`

```
[dependencies]
serde = { version = "1.0.94", features = ["derive"] }
serde_json = "1.0.40"
serde_derive = "1.0.94"
```

The *serde* crates are for **ser**ialization/**de**serialization, which we will need for the next section. 
 
As for some of the existing dependencies, the *failure* crate helps us with error handling and the *chrono* crate is the date time library. If you're curious there's more information [here](https://serde.rs/), [here](https://rust-lang-nursery.github.io/failure/), and [here](https://github.com/chronotope/chrono).

## JSON

🦀 Read in talk data from a file in JSON format  

- Make a git commit

👀 Take a look in `./devoxx/monday.json`. It contains information about a number of  conference talks, their times and some metadata. 

We are going to write a function which accepts a `day: &str` of "monday", tuesday" etc and build a `Vec` of `ScheduleItem` modelling just our two fields : `talk_title` & `from_date` (for now). 

As you can see the by the first entry, the *talkTitle* can be null. So we will need to handle this. The json properties are also in camelCase which we can't mirror in our code because the Rust compiler will complain.

- The first step is to add the following attributes (annotations) to your struct:

```rust
use serde_derive::Deserialize;

#[derive(Deserialize, Debug)]
#[serde(rename_all = "camelCase")]
pub struct ScheduleItem {
```
- Make the talk_title optional changing to the type to wrap with `Option`. This will break your previous efforts, you can choose to adopt your code to use `Option` or comment it out for now.  
- Create `get_talks_by_day` function to take a day of the week and return a `Vec<ScheduleItem>` using the signature `pub fn get_talks_by_day(day: &str) -> Result<Vec<ScheduleItem>, failure::Error>`
- Read the file contents to a String as you did in the `read_talks()` function
- Use the serde::from_str(...) to transform the file contents into a `Vec<ScheduleItem>`. This method will return a result of with an error type of serde_json::error. We need to map this to `failure::Error` with `.map_err(failure::Error::from)`


The following test and helper function will help prove the new function is correct 

```rust
    #[test]
    fn test_get_talks() {
        verify_get_talks(get_talks_by_day("monday"));
    }

    fn verify_get_talks(result: Result<Vec<ScheduleItem>, failure::Error>) {
        assert_eq!(result.is_ok(), true, "{:?}", result.err());
        let mut found_rust_lab = false;
        let expected_title = Some(String::from("Rust for Java Developers"));
        if let Ok(talks) = result {
            for talk in &talks {
                match talk {
                    ScheduleItem { talk_title: title, .. } if title == &expected_title => found_rust_lab = true,
                    _ => ()
                };
            }
        }
        assert_eq!(found_rust_lab, true);
    }
``` 

## HTTP

🦀 Use the Devoxx Conference API to populate `SchedulItem`s by day 

Instead of reading the information about items in the schedule we can consume them from [public devoxx API](https://dvbe19.cfp.dev/api/public/schedules/monday). To do this we'll use the [reqwest](https://docs.rs/reqwest/0.9.18/reqwest/) crate.

The endpoint we're interested in is:

[https://dvbe19.cfp.dev/api/public/schedules/{day}](https://dvbe19.cfp.dev/api/public/schedules/monday)

- Add `reqwest` version *0.9.18* to the `[dependencies]` section in `cargo.toml`  
- Create a new public function with signature `pub fn get_talks_by_day_api(day: &str) -> Result<Vec<ScheduleItem>, failure::Error> {
`  
- Construct the full url from the function input
- Use the reqwest crate to fetch the info and marshal to a Vec<ScheduleItem>.

<details>
  <summary>Hint</summary>

```rust
reqwest::get(&request_url)?.json()?
```
</details>

The following test re-uses the helper function from the previous section

```rust
    #[test]
    fn test_get_talks_api() {
        verify_get_talks(get_talks_by_day_api("monday"));
    }
```








### More skills required:
We can either work these into existing examples or a new section in part 1 for vec! and operating with iterators

 - lines() //iterators that called something else Lines, etc
 - line.split(",").collect::<Vec<&str>>();
 - FromStr trait
 - .as_str()
 - Vec, collect 
 - mapping error
 - .as_ref() for Option






# tui-rs

[tui-rs](https://github.com/fdehau/tui-rs) is like a component library for command line applications. It needs to use a backend library to handle the actual input and output to the terminal. For this we will use the [termion](https://github.com/redox-os/termion) backend. We won't need to go into too much detail about termion or the difference from tui-rs for this lab but you may wish to have a read through this [termion tutorial](https://ticki.github.io/blog/making-terminal-applications-in-rust-with-termion/) later. For now, it's enough to know that tui-rs is to termion perhaps loosely as JSF is to Servlets.

🦀 Add the following dependencies to your `Cargo.toml`

```
[dependencies]
termion = "1.5.3"
tui = "0.6.2"
```
## Scaffolding
Create the files `src/ui/util/mod.rs` and `src/ui/util/event.rs` with the following contents:
<details>
  <summary>mod.rs</summary>

```rust
pub mod event;
```
</details>

<details>
  <summary>event.rs</summary>

```rust
use std::io;
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

use termion::event::Key;
use termion::input::TermRead;

pub enum Event<I> {
    Input(I),
    Tick,
}

/// A small event handler that wrap termion input and tick events. Each event
/// type is handled in its own thread and returned to a common `Receiver`
pub struct Events {
    rx: mpsc::Receiver<Event<Key>>,
    input_handle: thread::JoinHandle<()>,
    tick_handle: thread::JoinHandle<()>,
}

#[derive(Debug, Clone, Copy)]
pub struct Config {
    pub exit_key: Key,
    pub tick_rate: Duration,
}

impl Default for Config {
    fn default() -> Config {
        Config {
            exit_key: Key::Char('q'),
            tick_rate: Duration::from_millis(250),
        }
    }
}

impl Events {
    pub fn new() -> Events {
        Events::with_config(Config::default())
    }

    pub fn with_config(config: Config) -> Events {
        let (tx, rx) = mpsc::channel();
        let input_handle = {
            let tx = tx.clone();
            thread::spawn(move || {
                let stdin = io::stdin();
                for evt in stdin.keys() {
                    match evt {
                        Ok(key) => {
                            if let Err(_) = tx.send(Event::Input(key)) {
                                return;
                            }
                            if key == config.exit_key {
                                return;
                            }
                        }
                        Err(_) => {}
                    }
                }
            })
        };
        let tick_handle = {
            let tx = tx.clone();
            thread::spawn(move || {
                let tx = tx.clone();
                loop {
                    tx.send(Event::Tick).unwrap();
                    thread::sleep(config.tick_rate);
                }
            })
        };
        Events {
            rx,
            input_handle,
            tick_handle,
        }
    }

    pub fn next(&self) -> Result<Event<Key>, mpsc::RecvError> {
        self.rx.recv()
    }
}

```
</details>

We won't go into the details of these files. They are taken from part of the [tui-rs examples](https://github.com/fdehau/tui-rs/tree/master/examples/util) and are used to spawn a separate thread to capture keyboard input as events, which we will use to control our command-line application.

Create the files `src/ui/screen.rs` and `src/ui/app.rs` with the following content:

<details>
  <summary>screen.rs</summary>

```rust
use std::io;
use std::io::Write;

use termion::event::Key;
use termion::input::MouseTerminal;
use termion::raw::IntoRawMode;
use termion::screen::AlternateScreen;
use tui::{Frame, Terminal};
use tui::backend::{Backend, TermionBackend};
use tui::layout::{Alignment, Constraint, Direction, Layout, Rect};
use tui::style::{Color, Modifier, Style};
use tui::widgets::{Block, Borders, Paragraph, SelectableList, Tabs, Text, Widget};

use crate::ui::app::{App, Mode};
use crate::ui::util::event::{Event, Events};
use termion::cursor::Goto;

pub fn run() -> Result<(), failure::Error> {
    // Terminal initialization
    let stdout = io::stdout().into_raw_mode()?;
    let stdout = MouseTerminal::from(stdout);
    let stdout = AlternateScreen::from(stdout);
    let backend = TermionBackend::new(stdout);
    let mut terminal = Terminal::new(backend)?;
    terminal.hide_cursor()?;

    // Key input events
    let events = Events::new();

    let mut app = App::new()?;

    // render / event loop
    loop {
        draw(&mut terminal, &app)?;

        // stdout is buffered, flush it to see the effect immediately when hitting backspace.
        io::stdout().flush().ok();

        handle_events(&events, &mut app)?;

        if app.should_quit {
            break;
        }
    }
    Ok(())
}

fn handle_events(events: &Events, app: &mut App) -> Result<(), failure::Error> {
    match events.next()? {
        Event::Input(input) => match input {
            Key::Ctrl('c') | Key::Ctrl('d') => app.should_quit = true,
            Key::Char('\t') => app.next_tab()?,
            Key::Left => app.previous_tab()?,
            Key::Right => app.next_tab()?,
            Key::Down => app.next_talk(),
            Key::Up => app.previous_talk(),
            Key::Char('\n') if app.mode == Mode::Normal => {
                if let Some(selected) = app.selected {
                    if let Some(_talk) = app.talks.get(selected) {
//                          pressed enter on a talk
                    }
                }
            }
            Key::Char('\n') if app.mode == Mode::Search => {
                app.mode = Mode::Filtered;
            }
            Key::Char('/') => {
                app.mode = Mode::Search;
            }
            Key::Esc => {
                app.search_text = "".to_string();
                app.mode = Mode::Normal
            },
            Key::Backspace if app.mode == Mode::Search => {
                app.search_text.pop();
            }
            Key::Char(c) if app.mode == Mode::Search => {
                app.search_text.push(c);
            }
            _ => {}
        },
        Event::Tick => {
            app.advance();
        }
    }
    Ok(())
}

fn draw<B: Backend + std::io::Write>(terminal: &mut Terminal<B>, app: &App) -> Result<(), failure::Error> {
    terminal.draw(|mut f| {
        let chunks = Layout::default()
            .direction(Direction::Vertical)
            .constraints(
                [
                    Constraint::Length(8), // banner
                    Constraint::Length(3), // tabs
                    Constraint::Min(20),   // main content
                    Constraint::Length(1)  // search bar
                ].as_ref()
            )
            .split(f.size());

        let (banner_panel, tab_panel, main_panel, search_panel) =
            (chunks[0], chunks[1], chunks[2], chunks[3]);

        draw_banner(&mut f, banner_panel);
        draw_tabs(&mut f, tab_panel, app);
        draw_search_bar(&mut f, search_panel, &app);
        draw_main_content(&mut f, main_panel, app);

    }).map_err(failure::Error::from)?;
    manage_cursor(terminal, app)
}

fn manage_cursor<B>(terminal: &mut Terminal<B>, app: &App) -> Result<(), failure::Error>
    where
        B: Backend + std::io::Write
{
    if let Ok(rect) = terminal.size() {
        write!(
            terminal.backend_mut(),
            "{}",
            Goto((app.search_text.len() +2 ) as u16, rect.height  as u16)
        )?;
    }

    if app.mode == Mode::Search {
        terminal.show_cursor()?;
    } else {
        terminal.hide_cursor()?;
    }
    Ok(())
}

fn draw_banner<B>(f: &mut Frame<B>, area: Rect)
    where
        B: Backend
{
    let banner = vec![
        Text::raw(String::from(r#"________                                      _________      .__               .___    .__          "#) + "\n"),
        Text::raw(String::from(r#"\______ \   _______  _________  ______  ___  /   _____/ ____ |  |__   ____   __| _/_ __|  |   ____  "#) + "\n"),
        Text::raw(String::from(r#" |    |  \_/ __ \  \/ /  _ \  \/  /\  \/  /  \_____  \_/ ___\|  |  \_/ __ \ / __ |  |  \  | _/ __ \ "#) + "\n"),
        Text::raw(String::from(r#" |    `   \  ___/\   (  <_> >    <  >    <   /        \  \___|   Y  \  ___// /_/ |  |  /  |_\  ___/ "#) + "\n"),
        Text::raw(String::from(r#"/_______  /\___  >\_/ \____/__/\_ \/__/\_ \ /_______  /\___  >___|  /\___  >____ |____/|____/\___  >"#) + "\n"),
        Text::raw(String::from(r#"        \/     \/                \/      \/         \/     \/     \/     \/     \/               \/ "#) + "\n")
    ];

    Paragraph::new(banner.iter())
        .style(Style::default().fg(Color::White).bg(Color::Black))
        .alignment(Alignment::Left)
        .style(Style::default().fg(Color::Cyan))
        .wrap(false)
        .render(f, area);
}

fn draw_tabs<B>(f: &mut Frame<B>, area: Rect, app: &App)
    where
        B: Backend
{
    Tabs::default()
        .block(Block::default().borders(Borders::ALL).title("Day"))
        .titles(&["Monday","Tuesday","Wednesday","Thursday", "Friday"])
        .select(app.day.num_days_from_monday() as usize)
        .style(Style::default().fg(Color::Cyan))
        .highlight_style(Style::default().fg(Color::Yellow))
        .render(f, area);
}

fn draw_main_content<B>(f: &mut Frame<B>, area: Rect, app: &App)
    where
        B: Backend
{
    let chunks = Layout::default()
        .direction(Direction::Horizontal)
        .constraints([
            Constraint::Percentage(50), // master panel
            Constraint::Percentage(50)  // detail panel
        ].as_ref())
        .split(area);

    let (master, detail) = (chunks[0], chunks[1]);

    draw_master(f, master, app);
    draw_detail(f, detail, app);
}

fn draw_master<B>(f: &mut Frame<B>, area: Rect, app: &App)
    where
        B: Backend
{
    let style = Style::default().fg(Color::White).bg(Color::Black);
    SelectableList::default()
        .block(Block::default().borders(Borders::ALL).title("Schedule"))
        .items(&app.talk_titles())
        .select(app.selected)
        .style(style)
        .highlight_style(style.bg(Color::LightGreen).fg(Color::White).modifier(Modifier::BOLD))
        .highlight_symbol(">")
        .render(f, area);
}

fn draw_detail<B>(f: &mut Frame<B>, area: Rect, app: &App)
    where
        B: Backend
{
    let text = vec![
        Text::raw(String::from("TODO: Talk details"))
    ];

    Paragraph::new(text.iter())
        .block(Block::default().title("Details").borders(Borders::ALL))
        .style(Style::default().fg(Color::White).bg(Color::Black))
        .alignment(Alignment::Left)
        .wrap(true)
        .render(f, area);
}

fn draw_search_bar<B>(f: &mut Frame<B>, area: Rect, app: &App)
    where
        B: Backend
{
    if app.mode == Mode::Search || app.mode == Mode::Filtered {
        Paragraph::new([Text::raw(format!("/{}", app.search_text))].iter())
            .style(Style::default().fg(Color::Yellow))
            .render(f, area);
    }
}
```

</details>


<details>
  <summary>app.rs</summary>

```rust
use chrono::{Weekday, DateTime, Utc};
use chrono::Weekday::Mon;
use crate::devoxx::model::ScheduleItem;
use crate::devoxx::get_talks_by_day;
use std::time::UNIX_EPOCH;

#[derive(PartialEq)]
pub enum Mode {
    Normal,
    Filtered,
    Search
}

pub struct App {
    pub day: Weekday,
    pub talks: Vec<ScheduleItem>,
    pub selected: Option<usize>,
    pub search_text: String,
    pub mode: Mode,
    pub should_quit: bool
}

impl App {
    pub fn new() -> Result<App, failure::Error> {
        // TODO: load the talks
        let talks = vec![
            ScheduleItem {
                talk_title: Some(String::from("TODO: load talks")),
                from_date: DateTime::<Utc>::from(UNIX_EPOCH)
            }
        ];

        Ok(App {
            day : Weekday::Mon,
            talks,
            search_text: String::new(),
            selected: Some(0),
            mode : Mode::Normal,
            should_quit: false
        })
    }

    pub fn advance(&mut self) {
        //tick
    }

    pub fn get_selected(&self) -> Option<&ScheduleItem> {
        self.selected.map(|i |{
            self.talks.get(i).unwrap()
        })
    }

    pub fn talks(&self) -> Vec<&ScheduleItem> {
        self.talks
            .iter()
            .filter(|&talk| self.filter(talk))
            .collect()
    }

    pub fn talk_titles(&self) -> Vec<&str> {
        // TODO: get the titles from self.talks()
        self.talks()
            .iter()
            .map(|talk| talk.talk_title.as_ref().map_or("", String::as_str))
            .collect()
    }

    fn filter(&self, talk: &ScheduleItem) -> bool {
        // TODO: filter by &self.search_text
       true
    }

    pub fn next_tab(&mut self) -> Result<(), failure::Error> {
        let new_day = if self.day == Weekday::Fri { Weekday::Mon } else { self.day.succ() };
        self.set_current_day(new_day)
    }

    pub fn previous_tab(&mut self) -> Result<(), failure::Error> {
        let new_day = if self.day == Weekday::Mon { Weekday::Fri } else { self.day.pred() };
        self.set_current_day(new_day)
    }

    fn set_current_day(&mut self, day: Weekday) -> Result<(), failure::Error>{
        self.day = day;
        // TODO: reload data

        self.selected = Some(0);
        Ok(())
    }

    pub fn next_talk(&mut self) {
        self.selected = if let Some(selected) = self.selected {
            if selected >= self.talks().len() - 1 {
                Some(0)
            } else {
                Some(selected + 1)
            }
        } else {
            Some(0)
        }
    }

    pub fn previous_talk(&mut self) {
        self.selected = if let Some(selected) = self.selected {
            if selected > 0 {
                Some(selected - 1)
            } else {
                Some(self.talks().len() - 1)
            }
        } else {
            Some(0)
        }
    }
}
```

</details>

Create the file `src/ui/mod.rs` and include the `util`, `screen` and `app` modules:

```rust
pub mod util;
pub mod screen;
pub mod app;
```

Add the `ui` module to `src/main.rs`:

```rust
mod ui;
```

Scaffolding done. On with the show.

## Skeleton App

- Update the `main` function in `src/main.rs` to call the `run()` function in `screen.rs`
- You will need to change the signature of `main()` to return a type that matches `run()`
- From the command-line in the project directory, try `cargo run`

You should now have something that looks like this 

<img src="./skeleton.png"/>

(<kbd>Ctrl</kbd><kbd>C</kbd> to quit)

There are plenty of TODOs:  

  👀 The Day panel has a tab for each day of the conference. You can navigate between them using Tab or the Left and Right arrow keys. No data is refreshed when navigating - we'll have to fix that.  
  👀 The Schedule panel will show a list of talks for that day that can be navigated using the Up and Down arrows but it is sadly empty at the moment.  
  👀 The Details panel will show information about the selected talk from the Schedule panel but it's not there yet.  

## Loading the schedule

- Find the TODO in `App::new()` in `app.rs`
- Use the `get_talks_by_day()` function you implement earlier to populate the list
- Defaulting to Monday would seem sensible
- There will be some blank lines in the list. Not everything has a title. Let's fix that in the next section.

## More data

There is plenty more fields in the json data that we are currently ignoring. Let's model some more of them in `ScheduleItem`.

- Update the `ScheduleItem` struct fields as follows and also define the new structs `Tag` and `Speaker`:

```rust
#[derive(Deserialize, Debug)]
#[serde(rename_all = "camelCase")]
pub struct ScheduleItem {
    pub talk_title: Option<String>,
    pub talk_description: Option<String>,
    pub tags: Option<Vec<Tag>>,
    pub room_name: String,
    pub from_date: DateTime<Utc>,
    pub to_date: DateTime<Utc>,
    pub session_type_name: Option<String>,
    pub speakers: Option<Vec<Speaker>>,
    pub timezone: String
}

#[derive(Deserialize, Debug)]
#[serde(rename_all = "camelCase")]
pub struct Speaker {
    pub id: u32,
    pub first_name: String,
    pub last_name: String,
    pub company: Option<String>
}

#[derive(Deserialize, Debug)]
pub struct Tag {
    pub name: String
}
```

- The new fields will break your `to_schedule` function in `src/devoxx/mod.rs`. 
- Comment out or remove `to_schedule`, `get_schedule_items` and `test_structured_data` - they're no longer needed

Some 'talks' in the API are placeholders for things like lunch and breaks. They dont have `talk_title`s, they're better described by `session_type_name`. We can create a method that abstracts this wrinkle. 

- Create an `impl` function for `ScheduleItem` called `get_title` with the signature `pub fn get_title(&self) -> &str`, which returns either `talk_title` if present or `session_type_name` that is there, and if neither are present just returns a blank string slice, "".
- In the `talk_titles` function of `app.rs`, update the `.map()` closure to use the new `get_title` function
- 🔎 There are few ways to do this 
  - Nested `match` operators
  - `if let` syntax
  - `match` that destructures the struct
- `cargo run` the app. The blank lines in the list should be gone

## Populating the details

- Find the TODO in the `draw_detail` function in `screen.rs`
- Get the currently selected (in the Schedule list) talk using `app.get_selected()`, which returns an `Option` so you'll need to `match` on it or otherwise unwrap it.
- Try writing some details of the talk to the existing `text` Vector. The title, room and from and to dates seems like the minimum required to be useful.

<details>
  <summary>Hint</summary>

```rust
Text::styled(format!("Title: {}\n", talk.get_title()), Style::default().fg(Color::Yellow)),
Text::raw(String::from("\n")),
Text::raw(format!("Room : {}\n", talk.room_name)),
Text::raw(format!("From : {}\n", talk.from_date)),
Text::raw(format!("To   : {}\n", talk.to_date))
```
</details>

- `cargo run` the app again. We should now be able to navigate the list and display the details of the talks

## Temporal anomaly

You may have noticed that the from and to dates are in UTC. It would be better if times were local to Antwerp.

- Add two more `impl` functions to `ScheduleItem`: `local_from_date` and `local_to_date`
- The functions should use [chrono_tz::Tz](https://docs.rs/chrono-tz/0.5.1/chrono_tz/) to parse the `timezone` field of `ScheduleItem` then apply that `Tz` to the `from_date` and `to_date`, respectively.
- Convert the resulting date to rfc2822 format using the appropriate DateTime function to make it a little more human-readable
- Update `draw_detail` to use these new date functions

## More details please

It would be useful to see a description of the talk and maybe the speakers too. The description is an `Option<String>` which is something we've dealt with before. The speakers are a bit trickier as it's an `Option<Vec<Speaker>>`.

- Add a `speaker_names` `impl` function to `ScheduleItem` with the signature `pub fn speaker_names(&self) -> String`
- Get the full name of each speaker for the talk by `format!`ing the first and last name with a space in between, then joining the full names, comma-delimited where there are multiple speakers for a talk

<details>
  <summary>Cheat</summary>

```rust
pub fn speaker_names(&self) -> String {
    self.speakers
        .unwrap_or_default()
        .iter()
        .map(|s| format!("{} {}",s.first_name, s.last_name))
        .collect::<Vec<String>>()
        .join(", ")
}
```
</details>

- Add another `impl` function to `ScheduleItem` to get the description if present, otherwise a blank &str slice, "".
- Update `draw_detail` to add the description and speakers to the details panel

## Fix the tabs

- Find the TODO in the `set_current_day` function of `app.rs`
- At this point, we have a `Weekday` enum and we need to call our `get_talks_by_day` function with a `&str` of the day name
- Create a function in `src/devoxx/mod.rs` called get_talks_by_weekday with the signature `pub fn get_talks_by_weekday(day: &Weekday, offline: bool) -> Result<Vec<ScheduleItem>, failure::Error>`
- This function should `match` the `Weekday` to the appropriate day name, `Weekday::Mon => "monday"` etc, and then call `get_talks_by_day`
- Spin up the app with `cargo run`, and you should now be able to use Tab or the Left and Right arrow keys to navigate the days of the schedule

## Search those talks

It would be nice to be able to search the talks for something of interest.

- Find the TODO in the `filter` function in `app.rs`
- Compare the value of `&self.search_text` with the `ScheduleItem` talk_title. Return true if the search_text appears in the title, otherwise false
- If the search_text is empty just return true

<p align="center">
  <img align="center" src="./ferris.gif"/>
</p>