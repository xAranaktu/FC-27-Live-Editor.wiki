# STD FILESYSTEM

Provides access to std::filesystem

## Functions

*List of functions for managing legacy files*

* [CreateDirectories](#CreateDirectories)
* [DeleteDirectories](#DeleteDirectories)

## CreateDirectories

*Access to std::filesystem::create_directories*

> *Declaration*

```
void CreateDirectories(string fpath)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| string | fpath | file path |

> *Returns*

Doesn't return anything

> *Example*

```
CreateDirectories(string.format("%s\\Desktop\\LUA_CreateDirectories_TEST", os.getenv('USERPROFILE')))
```

## DeleteDirectories

*Access to std::filesystem::remove_all*

> *Declaration*

```
void DeleteDirectories(string fpath)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| string | fpath | file path |

> *Returns*

Doesn't return anything

> *Example*

```
DeleteDirectories(string.format("%s\\Desktop\\LUA_CreateDirectories_TEST", os.getenv('USERPROFILE')))
```