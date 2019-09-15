### Config.yml

## Config.yml has Messages.yml inside it, so, config and messages are in the same file

### How to use/configure

`Config section`

`Title: Will enable users titles on join`

`TitlePublic: Will make users titles public (shown to everyone on the server) on join`

`VipTitlePublic: Will make vip titles public (shown to everyone on the server) on join`

`StaffTitlePublic: Will make staff titles public (shown to everyone on the server) on join`

`CustomJoin: Enable the custom join message`

`CustomLeave: Enable the custom leave message`

`FixSkins: This will fix the skins on offline-mode servers`

`EnableSkinsPerms: If enabled, players will need Skin permission to fix their skin`

`HumanVerify: Enable human verification (Kicks player on first-join)`

`Motd: Enable MOTD on join`

`OpProtect: (Since I decided to make a join plugin) I tought that would be a good idea to insert "security join related options" to the plugin, this will check if the player has OP but doesn't have Op permission`

`IpProtect: Will check if the "common-ip" is the same that the actual player's Ip, so it's a way to "stop" VPN, but may don't work correctly due sometimes, the players IP changes automatically`

`IpPunishType: There're 2 punishment types for IpProtect, kick (Will kick the player and change his common-ip), and ban (Will ban the player and change his common-ip, to avoid getting banned 2 times if he gets unbanned)`

`JoinLighting: Summon a lighting on join`

`ForceLighting: Force lighting to specific group (User, Vip, Staff) Will only work if JoinLighting is disabled`

`UsePlayerPermAsLighting: This will use player permission as lighting permission`

`UseVipPermAsLighting: This will use Vip permission as lighting permission`

`UseStaffPermAsLighting: This will use Staff permission as lighting permission`

`JoinExplosion: Enable explosion on join (Player will spawn over 10 blocks and a explosion will appear when he touches ground)`

`ForceExplosion: Force explosion to specific group (User, Vip, Staff) Will only work if JoinLighting is disabled`

`UsePlayerPermAsExplosion: This will use player permission as explosion permission`

`UseVipPermAsExplosion: This will use Vip permission as explosion permission`

`UseStaffPermAsExplosion: This will use Staff permission as explosion permission`

`EnderDragonEffects: (Currently innactive [Always true]) Control dragon effect (Dragon effect means that the ender dragon death animation appears after player touches ground on JoinExplosion)`

`Permissions:`
  `User: User permission`
  `Lighting: Lighting permission`
  `Explosion: Explosion permission`
  `Skin: Skin fix permission (Only work if "UseSkinPermission" is enabled)`
  `Vip: Vip permission`
  `Staff: Staff permission`
  `Op: Op permission (avoid getting kicked if you have OP and OpProtect is enabled)`
  `OpWarn: Op warn permission (The permission to see the message if a player with OP joins and OpProtect is disabled)`

`Messages section`

`reload: Not in use, for now`

`TitleMessage: Players title`
`Subtitle: Players subtitle`
`(Placeholders: {player} / {server} / {online} / {max} )`

`VipTitle: Vips title`
`VipSubtitle: Vips subtitle`
`(Placeholders: {vip} )`

`StaffTitle: Staffs title`
`StaffSubtitle: Staffs subtitle`
`(Placeholders: {staff} )`

`Join: Join message`
`Leave: Leave message `
`(Placeholders: {player} )`

`Separator: Separator line shown on Motd message if enabled`
`Example: ![](https://i.imgur.com/ksXEBRM.jpg)`

`MotdMessage: Motd message, USE THIS FORMAT: `
`- "&aMessage"`
`- "&bMessage 2"`
`- "&bMessage 3"`
`(Placeholders: {player} / {server} / {online} / {max} )`

`NewsTitle: News title shown on Motd (If motd is enabled and News is not blank)`

`News: News message, leave blank to disable (News: ""), USE THIS FORMAT: `
`- "&aNews"`
`- "&bNews2"`
`- "&bNews3"`

`Kick: Kick message if OpProtect is enabled and player joins without Op permission`

`IpPunish: Message sent to player when he joins with a different IP from common-ip`
`(Placeholders: {newline} / {doubleline} )`

`VerifyKick: Human verification kick message`

`OpProtectionOffWarning: Warning message when a players has OP but doesn't have Op permission and OpProtect is disabled`
`(Placeholders: {player} )`

`DragonBarMessage: Message shown on Ender Dragon boss bar (When a player with Explosion permission joins)`
`Due 1.8 low compatibility with BossBars, this can't be disabled, but boss bar will be shown only to near`
`players`
`(Placeholders: {player} / {online} / {max} )`