Backpacks are created in the backpacks.yml file. There is no limit to how many you can create.

You simply just have to copy and paste the format. The only thing that has to change is the backpack id. For example, 'default'.

![image](https://user-images.githubusercontent.com/89465588/163754153-0b9dd89b-051a-483e-92e5-8a32df21006b.png)

```backpacks:
  default: # This is the only thing that has to change. This is the name of the backpack.
    item-material: 'CHEST'
    display-name: '&a&lDefault Backpack'
    display-lore:
      - '&2&lKeys:'
      - ' '
      - '&2&l | &a{Common}: &7{Common-amount}'
      - '&2&l | &a{Rare}: &7{Rare-amount}'
      - '&2&l | &a{Epic}: &7{Epic-amount}'
      - ' '
      - '&2&lStatistics:'
      - ' '
      - '&2&l | &aOwner: &7{owner}'
      - '&2&l | &aCurrent Capacity: &7{current-capacity}'
      - '&2&l | &aTotal Capacity: &7{capacity}'
      - '&2&l | &aMaximum Capacity Upgrade: &7{max-capacity}'
    key-whitelist:
      - 'Common'
      - 'Rare'
      - 'Epic'
    soulbound: false
    requires-permission:
      enabled: true
      permission: 'keybackpacks.use.default'
    keep-on-death: true
    capacity:
      type: 'LIMITED'
      default-capacity: 150
      max-capacity: 10000
    is-upgradeable: true
    key-open:
      open-sound:
        enabled: true
        sound: 'ENTITY_PLAYER_LEVELUP'
      open-particles:
        enabled: true
        particle: 'SPELL_WITCH'
    key-withdraw:
      withdraw-sound:
        enabled: true
        sound: 'ENTITY_PLAYER_LEVELUP'
      withdraw-particles:
        enabled: true
        particle: 'PORTAL'
    key-deposit:
      deposit-sound:
        enabled: true
        sound: 'ENTITY_PLAYER_LEVELUP'
      deposit-particles:
        enabled: true
        particle: 'DRAGON_BREATH'
    upgrades:
      upgrade-sound:
        enabled: true
        sound: 'ENTITY_DONKEY_CHEST'
      upgrade-particles:
        enabled: true
        particle: 'FLAME'
      upgrades:
        1:
          # If you want this slot to appear in the menu.
          enabled: true
          # The amount of capacity upgradeable.
          capacity-amount: 10
          # The price it will cost.
          price: 1000
        2:
          enabled: true
          capacity-amount: 25
          price: 2000
        3:
          enabled: true
          capacity-amount: 50
          price: 3000
        4:
          enabled: true
          capacity-amount: 75
          price: 4000
        5:
          enabled: true
          capacity-amount: 100
          price: 5000
        6:
          enabled: true
          capacity-amount: 200
          price: 6000
        7:
          enabled: true
          capacity-amount: 500
          price: 7000
        8:
          enabled: true
          capacity-amount: 750
          price: 8000
        9:
          enabled: true
          capacity-amount: 1000
          price: 9000
```

To use a custom texture player head as the backpack item, you have to add in the texture by adding in 'head-texture' underneath 'item-material'.
For example:
![image](https://user-images.githubusercontent.com/89465588/163754439-adfd463f-3d66-403c-9f4a-4e45a085933f.png)
In this instance, I used a minecraft texture url. However, you can use a player IGN or base64 string as well.