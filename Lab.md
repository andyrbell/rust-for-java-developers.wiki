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

## Section 4 - JSON

🦀 Read in talk data from a file in JSON format  

👀 Take a look in `./devoxx/monday.json`. It contains information about a number of conference talks, their times and some metadata. 

We are going to write a function which accepts a `day: &str` of "monday", tuesday" etc and builds a `Vec` of `Talk` from the JSON input. 

As you can see the by the first entry, the *talkTitle* can be null, which is why `talk_title` in the `Talk` struct is an `Option` of `String` to handle that case. The same applies to various other fields in there. The json properties are also in camelCase which we can't mirror in our code because the Rust compiler will complain.

- The first step is to add the following attributes (annotations) to your `Talk` struct, as well as the `Speaker` and `Tag` structs:

```rust
use serde_derive::Deserialize;

#[derive(Deserialize, Debug)]
#[serde(rename_all = "camelCase")]
pub struct ... {
```
- Find the `get_talks_by_day_file` function
- Rename the input parameter from `_day` to `day`, as the underscore is just to prevent the compiler complaining about unused variables
- Read the file contents to a String as you did in the `read_talks()` function
- Use the serde::from_str(...) to transform the file contents into a `Vec<Talk>`. This method will return a result of with an error type of serde_json::error. We need to map this to `failure::Error` with `.map_err(failure::Error::from)`


The `test_get_talks()` test will help prove the function is correct. Remove the `#[ignore]` attribute from the test before running it.

```bash
cargo test devoxx::tests::test_get_talks
```

## Section 5 - HTTP

🦀 Use the Devoxx Conference API to populate `Talk`s by day 

Instead of reading the schedule data from file we can consume it from the [public Devoxx API](https://dvbe19.cfp.dev/api/public/schedules/). To do this we'll use the [reqwest](https://docs.rs/reqwest/0.9.18/reqwest/) crate.

The endpoint we're interested in is:

[https://dvbe19.cfp.dev/api/public/schedules/{day}](https://dvbe19.cfp.dev/api/public/schedules/monday)

- Add `reqwest` version *0.9.18* to the `[dependencies]` section in `Cargo.toml` 
- Rename the input parameter from `_day` to `day`, as the underscore is just to prevent the compiler complaining about unused variables 
- Find the function `get_talks_by_day_api` with signature `pub fn get_talks_by_day_api(day: &str) -> Result<Vec<Talk>, failure::Error> {
`  
- Construct the full url from the function input, making use of the `DEVOXX_HOST` const already defined in the module.
- Use the reqwest crate to fetch the info and marshal to a Vec<Talk>.

<details>
  <summary>Hint</summary>

```rust
reqwest::get(&request_url)?.json()?
```
</details>

The `test_get_talks_api()` test will help prove the function is correct. Remove the `#[ignore]` attribute from the test before running it.

```bash
cargo test devoxx::tests::test_get_talks_api
```

# tui-rs

[tui-rs](https://github.com/fdehau/tui-rs) is like a component library for command line applications. It needs to use a backend library to handle the actual input and output to the terminal. For this we will use the [termion](https://github.com/redox-os/termion) backend. We won't need to go into too much detail about termion or the difference from tui-rs for this lab but you may wish to have a read through this [termion tutorial](https://ticki.github.io/blog/making-terminal-applications-in-rust-with-termion/) later. For now, it's enough to know that tui-rs is to termion perhaps loosely as JSF is to Servlets.

👀 Your `Cargo.toml` already has the `tui` and `termion` crates in its dependencies section.

```
[dependencies]
termion = "1.5.3"
tui = "0.6.2"
```

## Skeleton App

- From the command-line in the project directory, try `cargo run`

You should have something that looks like this 

<img src="./skeleton.png"/>

(<kbd>Ctrl</kbd><kbd>C</kbd> to quit)

There are plenty of TODOs:  

  👀 The Day panel has a tab for each day of the conference. You can navigate between them using Tab or the Left and Right arrow keys. No data is refreshed when navigating - we'll have to fix that.  
  👀 The Schedule panel will show a list of talks for that day that can be navigated using the Up and Down arrows but it is sadly empty at the moment.  
  👀 The Details panel will show information about the selected talk from the Schedule panel but it's not there yet.  

## Loading the schedule

- Find the TODO in `App::new()` in `app.rs`
- Use the `get_talks_by_weekday()` in the devoxx module to populate the list
  - it takes a `chrono::Weekday` and an offline bool, which we will make use of in a later section. For now just pass it through along with the Weekday
- Defaulting the Weekday to Monday would seem sensible
- Try running the app again with `cargo run`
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