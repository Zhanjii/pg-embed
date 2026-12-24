# Unreleased (Zhanjii fork)
___
This fork is consumed by git rev, not by version, so `Cargo.toml` stays at 0.7.x; a version cut from it would need a minor bump for the breaking changes below.

### Feature
- `PgFetchSettings.local_binaries_dir` (default `None`) runs an existing PostgreSQL installation instead of downloading one; missing executables fail `PgEmbed::new` with `InvalidPgPackage`
- `PgFetchSettings::download_url()` exposes the download url; a trailing `/` on `host` is ignored

### Fix
- On Windows, download mode now looks for `bin/initdb.exe` when deciding whether the binaries are already cached, so it no longer re-downloads and re-unpacks PostgreSQL on every start; `PgAccess.pg_ctl_exe` / `init_db_exe` include the `.exe` suffix on Windows in both modes (unchanged on other platforms)
- A download answering with a non-success HTTP status now fails with `DownloadFailure` naming the url and status, instead of unpacking the error page as a zip
- A failed or cancelled binaries acquisition no longer leaves its status "in progress", which made every other `PgEmbed` for the same cache directory in the process wait forever; after a failure, one of the waiting instances claims the retry and the others keep waiting (an instance starting its very first acquisition at the same moment can still overlap, as before)
- A tar extraction that fails part way (truncated download, full disk) is now reported as `UnpackFailure` instead of being ignored, and the partial `bin/initdb` is removed so the next start re-downloads instead of trusting a half-unpacked tree
- A process killed while unpacking (quit or crash on first start) no longer leaves a half-unpacked tree that every later start trusts: each run extracts the tar into its own `.unpack-staging-<pid>-<n>` inside the cache directory and moves its entries into place with `bin/` last, so `bin/initdb` appears only once everything else is there; a failed run removes its staging dir, one left by a killed process is cleared at the start of the next acquisition (before the download), and an existing complete cache is still used as is. A tree left half-unpacked by an earlier version is not detected
- The downloaded zip is flushed before it is unpacked; previously the last write could still be in flight, so unpacking occasionally read a short zip and the first acquisition failed with "Invalid zip header"
- Unpacking uses a maintained `zip` release (9.x) instead of 0.5, and `archiver-rs` is gone, along with the old `time` and `bzip2` releases they brought in; the `.txz` is written under its file name only, so a name with `../` in the package can't place it outside the cache directory. Building now needs Rust 1.89, which `zip` asks for

### Breaking Changes
- `PgFetchSettings` has a new public field `local_binaries_dir`; struct literals that list every field must add `local_binaries_dir: None` (literals using `..Default::default()` are unaffected)
- In local mode (`local_binaries_dir` set) the public `PgAccess.cache_dir` is the local installation directory and `zip_file_path` points into it (never written); code that drives acquisition or cleanup by hand with these fields must check for local mode first (`acquire_postgres` and `write_pg_zip` already refuse)
- `PgAccess::acquisition_needed()` is no longer a pure query after a peer's failed acquisition: a `true` result can mean this instance now holds the retry claim, which only `PgEmbed::acquire_postgres` releases. Callers that drive acquisition by hand must acquire after a `true` result, or other instances on the same cache directory keep waiting

# v0.6.5
___
### Fix
The errors introduced in v0.6.2 - v0.6.4 got fixed.
Big thanks to nicoulaj for his contribution

# v0.6.2 - v0.6.4
___
### Important notes
Due to error fixing for the Windows OS console some errors where introduced on other platforms.
Please use a newer version to prevent getting those errors.

# v0.6.0
___
### Feature
- Timeout can now be disabled through setting PgSettings{.., timeout: None}

### Breaking Changes
- PgSettings timeout attribute has been change to Option<Duration> (description above)

# v0.5.4
___
### Restructuring
- Extracted command execution

# v0.5.3
___
### Fix
- Fixed: Concurrent PgEmbed instances trying to acquire pg resources simultaneously

# v0.5.2
___
### Fix
- Password was created at wrong destination
- stopping db on drop fix

# v0.5.1
___
### Fix
- **PgEmbed**'s ***stop_db()*** did not execute on drop
- Multiple concurrent **PgEmbed** instances tried each to download the same resources when being setup

# v0.5.0
___
### Feature
> - Caching postgresql binaries
>    
>   Removed **executables_dir** attribute from **PgSettings**
> 
>   The downloaded postgresql binaries are now cached in the following directories:
>   
>   - On Linux:
>     
>     **$XDG_CACHE_HOME/pg-embed**
> 
>     or 
> 
>     **$HOME/.cache/pg-embed**
>   - On Windows: 
>     
>     **{FOLDERID_LocalAppData}/pg-embed**
>   - On MacOS:
> 
>     **$HOME/Library/Caches/pg-embed**
> 
>   Binaries download only happens if cached binaries are not found
> - Cleaner logging
>   
>   Logging is now done with the **log** crate. 
>   
>   In order to produce log output a logger implementation compatible with the facade has to be used.
>   
>   See https://crates.io/crates/log for detailed info
> 
>
### Breaking changes
**PgSettings** ***executables_dir*** attribute has been removed (*described above*).

### Thanks
❤️ - Big thanks to **nicoulaj** for his contribution

# v0.4.3
___
- migrator fix

# v0.4.2
___
- updated documentation

# v0.4.1
___
- updated documentation

# v0.4.0
___
### Fix
 - changed file path vars from String to PathBuf
 - password authentication

### Feature
> - added authentication methods to **PgSettings**
>   
>   Setting the **auth_method** property of **PgSettings**
>   to one of the following values will determine the authentication
>   method:
> 
>   - **PgAuthMethod::Plain**
>       
>       Plain-Text password
>   - **PgAuthMethod::Md5**
>       
>       Md5 password hash
> 
>   - **PgAuthMethod::ScramSha256**
> 
>       Sha256 password hash
>
> 

### Breaking changes
**PgSettings** has a new property called **auth_method** (*described above*).

This property has to be set.

# v0.3.2
___
### Fix
    - documentation updates

# v0.3.0
___
### Feature
> - added cargo features
> 
>   **rt_tokio** (*build with tokio async runtime and without sqlx db migration support*)
> 
>   **rt_tokio_migrate** (*build with tokio async runtime and sqlx db migration support*)

# v0.2.3
___
### Dependencies
    - added sqlx

### Fix
    - added start timeout

### Feature
    - added PgEmbed::create_database(name)

# v0.2.2
___

### Features
- added port setting to PgSettings

# v0.2.0
___

- switched from async-std to tokio
- switched from surf to reqwest

