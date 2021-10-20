```YAML
addons:
  private-games:
    cmd-admin-no-permission: '&cYou must be admin or higher to use this command.'
    cmd-private-no-permission: |-
      &9&l&m----------------------------
      &cYou do not have permission to use this command! You need
      &fYOUTUBE &crank or &6MVP&c++.
      &9&l&m----------------------------
    not-in-party: |-
      &9&l&m----------------------------
      &cYou are not currently in a party.
      &9&l&m----------------------------
    party-private-enable: |-
      &9&l&m----------------------------
      &7{player} &aenabled Private Game
      &9&l&m----------------------------
    party-private-disable: |-
      &9&l&m----------------------------
      &7{player} &cdisabled Private Game
      &9&l&m----------------------------
    arena-start:
      message:
      - '{player} &a&lhas enabled private game modifiers!'
      - '{modifiers}'
      - '&6-----------------------------------------------------'
      normal-modifier-format: ' &6- {modifier}'
      with-option-modifier-format: ' &6- {modifier}: &e{selected}'
    in-game-settings: |-
      &9&l&m----------------------------
      &cYou can not modify game settings in the game!
      &9&l&m----------------------------
    message-currently-selected: '&aCurrently Selected!'
    message-click-to-select: '&eClick to select!'
    format-currently-selected: '&aCurrently Selected: &7{selected}'
    scoreboard-placeholder: '&7[P]'
    menus:
      private-game-settings:
        settings:
          title: '&8Private Game Settings'
        contents:
          one-hit-one-kill:
            display-name: '&aOne Hit, One Kill'
            lore:
            - '&7Select which items should'
            - '&7instantly kill enemies.'
            - ''
            - '{status}'
          health-buff:
            display-name: '&aHealth Buff'
            lore:
            - '&7Buff All Players Health.'
            - ''
            - '{status}'
          low-gravity:
            display-name: '&aLow Gravity'
            lore:
            - '&7Experience low gravity... also'
            - '&7known as jump boost.'
            - ''
            - '{status}'
          speed:
            display-name: '&aSpeed'
            lore:
            - '&7Gotta go fast!'
            - ''
            - '{status}'
          respawn-time:
            display-name: '&aRespawn Time'
            lore:
            - '&8Game Specific'
            - ''
            - '&7Modify player respawn time.'
            - ''
            - '{status}'
          event-times:
            display-name: '&aEvent Times'
            lore:
            - '&8Game Specific'
            - ''
            - '&7Modify the time for events.'
            - ''
            - '{status}'
          no-emeralds:
            display-name: '&aNo Emeralds'
            lore:
            - '&8Game Specific'
            - ''
            - '&7Get rif of em hasty emeralds.'
            - ''
            - '{status}'
          no-diamonds:
            display-name: '&aNo Diamonds'
            lore:
            - '&8Game Specific'
            - ''
            - '&7To hell with those shiny things.'
            - ''
            - '{status}'
          disable-block-protection:
            display-name: '&aDisable Block Protection'
            lore:
            - '&8Game Specific'
            - ''
            - '&7Allow players to break any'
            - '&7blocks, excluding blocks around'
            - '&7generators and spawns.'
            - ''
            - '{status}'
          bed-instabreak:
            display-name: '&aBed Instabreak'
            lore:
            - '&8Game Specific'
            - ''
            - '&7Beds break with a single punch.'
            - ''
            - '{status}'
          max-team-upgrades:
            display-name: '&aMax Team Upgrades'
            lore:
            - '&8Game Specific'
            - ''
            - '&7All teams will start with maxed'
            - '&7out team upgrades.'
            - ''
            - '{status}'
          go-back:
            display-name: '&aGo Back'
            lore:
            - '&7To Play Bed Wars'
      health-buff:
        settings:
          title: '&8Health Buff'
        contents:
          normal-health:
            display-name: '&aNormal Health'
            lore:
            - '{status}'
          double-health:
            display-name: '&aDouble Health'
            lore:
            - '{status}'
          triple-health:
            display-name: '&aTriple Health'
            lore:
            - '{status}'
          go-back:
            display-name: '&aGo Back'
      speed:
        settings:
          title: '&8Speed'
        contents:
          no-speed:
            display-name: '&aNo Speed'
            lore:
            - '{status}'
          speed-I:
            display-name: '&aSpeed I'
            lore:
            - '{status}'
          speed-II:
            display-name: '&aSpeed II'
            lore:
            - '{status}'
          speed-III:
            display-name: '&aSpeed III'
            lore:
            - '{status}'
          go-back:
            display-name: '&aGo Back'
      respawn-time:
        settings:
          title: '&8Respawn Time'
        contents:
          one-second:
            display-name: '&a1 Second'
            lore:
            - '{status}'
          five-seconds:
            display-name: '&a5 Seconds'
            lore:
            - '{status}'
          ten-seconds:
            display-name: '&a10 Seconds'
            lore:
            - '{status}'
          go-back:
            display-name: '&aGo Back'
      event-times:
        settings:
          title: '&8Event Times'
        contents:
          half-slower:
            display-name: '&a0.5x - Slower'
            lore:
            - '{status}'
          normal-time:
            display-name: '&a1x - Normal'
            lore:
            - '{status}'
          double-faster:
            display-name: '&a2x - Faster'
            lore:
            - '{status}'
          quadruple-faster:
            display-name: '&a4x - Faster'
            lore:
            - '{status}'
          go-back:
            display-name: '&aGo Back'
          one-normal:
            display-name: '&a1x - Normal'
            lore:
            - '{status}'
          two-faster:
            display-name: '&a2x - Faster'
            lore:
            - '{status}'
          four-faster:
            display-name: '&a4x - Faster'
            lore:
            - '{status}'
    game-settings-item:
      display-name: '&aPrivate Game Settings &7(Right Click)'
      lore:
      - '&7Right click to manage private'
      - '&7game settings.'
    meaning-one-hit-one-kill: One Hit, One Kill
    meaning-health-buff: Health Buff
    meaning-low-gravity: Low Gravity
    meaning-speed: Speed
    meaning-respawn-time: Respawn Time
    meaning-event-times: Event Times
    meaning-no-emeralds: No Emeralds
    meaning-no-diamonds: No Diamonds
    meaning-disable-block-protection: Disable Block Protection
    meaning-bed-instabreak: Bed Instabreak
    meaning-max-team-upgrades: Max Team Upgrades
    meaning-normal-health: Normal Health
    meaning-double-health: Double Health
    meaning-triple-health: Triple Health
    meaning-no-speed: No Speed
    meaning-speed-I: Speed I
    meaning-speed-II: Speed II
    meaning-speed-III: Speed III
    meaning-one-second: 1 Second
    meaning-five-seconds: 5 Seconds
    meaning-ten-seconds: 10 Seconds
    meaning-half-slower: 0.5x - Slower
    meaning-normal-time: 1x - Normal
    meaning-double-faster: 2x - Faster
    meaning-quadruple-faster: 4x - Faster
    meaning-one-normal: 1x - Normal
    meaning-two-faster: 2x - Faster
    meaning-four-faster: 4x - Faster
```