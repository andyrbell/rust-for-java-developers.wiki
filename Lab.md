# Part 2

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

 - Function with signature `pub fn read_talks() -> Result<Vec<String>, failure::Error>`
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

🦀 Convert each line read in from talks.txt into a `Talk` struct
