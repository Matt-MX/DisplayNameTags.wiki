# Default Configuration

# Permission-based configuration

If you wish for different ranks to have unique appearances, we can use the `groups` section to configure as many as we wish.

> [!NOTE] 
> NameTags will first apply the `defaults` section then apply the highest group a user has permission to.

<details>
<summary>Example: MVP Rank</summary>

`config.yml`
```yml
defaults:
  text:
  - "<white>%player_name%"
  background: black

groups:
  mvp:
    background: red
```

Giving the player the permission node `nametags.groups.mvp` will give them a `red` nametag background!

</details>

# Extra Options

# Placeholders Support

NameTags will use **Placeholder API** if installed as well as relational placeholders _(as of version 1.5)_.

> [!NOTE]
> If placeholders such as `%player_name%` do not work, ensure you have the `Players` expansion installed.
> 
> PlaceholderAPI no longer comes with it installed by default.