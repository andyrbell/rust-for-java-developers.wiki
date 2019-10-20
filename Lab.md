# Part 2

We're going to build a command line application to browse the Devoxx Conference Schedule. We will use the [tui-rs](https://github.com/fdehau/tui-rs) crate for the user interface and [reqwest](https://docs.rs/reqwest/0.9.18/reqwest/), an HTTP client to call the schedule API.

## Beef up your crates 

🦀 Add the following 5 dependencies to your project in `Cargo.toml`

```
[dependencies]
serde_json = "1.0.40"
serde_derive = "1.0.94"
failure = "0.1"
chrono = { version = "0.4", features = ["serde"] }
chrono-tz = { version = "0.5.1", features = ["serde"] }
```
The *serde* crates are for **ser**ialization/**de**serialization, the *failure* crate helps us with error handling and the *chrono* crate is the date time library. If you're curious there's more information [here](https://serde.rs/), [here](https://rust-lang-nursery.github.io/failure/), and [here](https://github.com/chronotope/chrono)

## Reading file data

🦀 Write a function in the `devoxx` module (`src/devoxx/mod.rs`) to read in data from `./devoxx-data/talks.txt` 

 - Create the `src/devoxx/mod.rs` file, then add the line `mod devoxx;` to the top of `src/main.rs` to include the new file in the module tree
 - Use the function signature `pub fn read_talks() -> Result<Vec<String>, failure::Error>`
 - [`fs::read_to_string`](https://doc.rust-lang.org/std/fs/fn.read_to_string.html) will help!
 - Split the String into lines using `.lines()`
 - This will give string slices so you'll need to map to a `String`
 - `collect` to a `Vec`

The following test module will help prove you're winning
 
```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_read_talks() {
        assert_eq!(read_talks().is_ok(), true); 
        if let Ok(talks) = read_talks() {
            assert_eq!(talks.len(), 12);
            assert_eq!(&talks.get(0).unwrap()[..12], "Monty Python");

        }
    }
}
```

# Structured data

🦀 Convert each line read in from `talks.txt` into a `ScheduleItem` struct

- Create a new submodule `model.rs` under the devoxx module (include it with `pub mod model;` in `mod.rs`). In here we'll put our domain model.
- Create a `ScheduleItem` struct with two fields
  - `talk_title`, an owned `String`
  - `from_date`, a DateTime<Utc> from the `chrono` crate

- Define the function in the devoxx module:

```
pub fn get_schedule_items() -> Result<Vec<ScheduleItem>, failure::Error> {
    Ok(read_talks()?.iter().map(to_schedule).collect())
}
```

- Implement the `to_schedule` function 
  - Think about the signature, what should it be? 

  <details>
  <summary>Cheat</summary>
  
  ```rust
    fn to_schedule(s :&String) -> ScheduleItem {
    	!unimplemented!();
    }

  ```
</details>

  - The DateTime struct adheres to the `FromStr` trait, this method is key [DateTime::from_str(...)](https://docs.rs/chrono/0.4.9/chrono/struct.DateTime.html#impl-FromStr) 

This test will help prove you're on the right track

```rust 
    #[test]
    fn test_structured_data() {
        let items = get_schedule_items();
        assert_eq!(items.is_ok(), true);
        if let Ok(items) = items {
            assert_eq!(items.len(), 12);
            assert_eq!(items.get(0).unwrap().talk_title, "Monty Python meets the Cloud of Doom");
        }
    }
``` 

# JSON

🦀 Read in talk data from a file in JSON format  

- Make a git commit

👀 Take a look in `./devoxx/monday.json`. It contains information about a number of  conference talks, their times and some metadata. We are going to read in this file and build a `Vec` of `ScheduleItem` modelling just our two fields : `talk_title` & `from_date` (for now). 

As you can see the by the first entry, the *talkTitle* can null. So we will need to handle this. The json properties are also in camelCase which we can't mirror in our code because the Rust compiler will complain.

- Make the talk_tile optional with `Option`. This will break your previous efforts, you can choose to adopt your code to use `Option` or comment it out for now.  
- Create `get_talks_by_day` function to take a day of the week and return a `Vec<ScheduleItem>`  
- Use the serde::from_str(...) to transform the file into a `Vec<ScheduleItem>`. This method will return a result of with an error type of serde_json::error. We need to map this to `failure::Error`








## More skills required:
We can either work these into existing examples or a new section in part 1 for vec! and operating with iterators

 - lines() //iterators that called something else Lines, etc
 - line.split(",").collect::<Vec<&str>>();
 - FromStr triat
 - Vec, collect 
 - mapping error






# tui-rs

[tui-rs](https://github.com/fdehau/tui-rs) is like a component library for command line applications. It needs to use a backend library to handle the actual input and output to the terminal. For this we will use the [termion](https://github.com/redox-os/termion) backend. We won't need to go into too much detail about termion or the difference from tui-rs for this lab but you may wish to have a read through this [termion tutorial](https://ticki.github.io/blog/making-terminal-applications-in-rust-with-termion/) later. For now, it's enough to know that tui-rs is to termion perhaps loosely as JSF is to Servlets.

🦀 Add the following dependencies to your `Cargo.toml`

```
[dependencies]
termion = "1.5.3"
tui = "0.6.2"
```
