# Default Configuration

The `defaults` section is applied to all players online regardless of permissions.

### Options

All following entries should be under the `defaults` section OR a [group section](https://github.com/Matt-MX/DisplayNameTags/wiki/Configuration/#permission-based-configuration).

- `text` The text displayed as a String List
  - <details>
    <summary>Text Example</summary>

    > ```yml
    >   text:
    >   - "<red>%player_name%"
    >   - "<light_gray>%player_ping%"
    > ```

  </details>

- `background` The background color as a hex (AARRGGBB or RRGGBB) or named text color.
  - <details>
    <summary>Hex Example</summary>

    > ```yml
    >   background: "#AAFFBB"
    > ```

  </details>
  
  - <details>
    <summary>Hex Example (With opacity)</summary>

    > ```yml
    >   background: "#90AAFFBB" # The first two chars (90 in this example) are the text opacity as a hex.
    > ```

  </details>

  - <details>
    <summary>Named Color</summary>

    > ```yml
    >   background: red # By default this will apply the opacity of 0x40 (Mojank's default)
    > ```

  </details>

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