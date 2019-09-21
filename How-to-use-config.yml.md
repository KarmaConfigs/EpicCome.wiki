### Config.yml

## Default config.yml:

## How does the config works

SendCommandFeedback >> Choose if commands should send feedback

AdminCommandFeedback >> Choose if reload commands should send feedback

JoinSpawn >> Choose if players should be teleported to spawn on join if its set

Title >> Enable/Disable titles

TitlePublic >> Choose if users title should be sent to everyone or only to the player

VipTitlePublic >> Choose if vip titles should be sent to everyone or only to the player

StaffTitlePublic >> Choose if staff titles should be sent to everyone or only to the player

CustomJoin >> Enable/Disable custom join message

CustomLeave >> Enable/Disable custom leave message

FixSkins >> Restore player skin on join if he has

EnableSkinsPerms >> Enable/Disable permissions for FixSkins

DefaultSkin >> Default skin for players with EnableSkinsPerms but doesn't have skin

Motd >> Enable/Disable on-join motd

OpProtect >> Enable/Disable auto-kick op without OP permission

HumanVerify >> Enable/Disable human verification on first-join

IpProtect >> Enable/Disable IP protection (Checks if player Ip is the same as common IP)

IpPunishType >> Choose punishment for IpProtect (If player joins with different IP from common IP)

JoinLighting >> Enable/Disable a lighting on join

ForceLighting >> Force lighting effect even if JoinLighting is disabled ( Only will work if JoinLighting is disabled )

UsePlayerPermAsLighting >> Use user permission as lighting permission

UseVipPermAsLighting >> Use vip permission as lighting permission

UseStaffPermAsLighting >> Use staff permission as lighting permission

JoinExplosion >> Summon explosion on join

ForceExplosion >> Force explosion effect even if Join Explosion is disabled ( Only will work if JoinExplosion is disabled )

UsePlayerPermAsExplosion >> Use user permsision as explosion permission

UseVipPermAsExplosion: Use vip permission as explosion permission

UseStaffPermAsExplosion: Use staff permission as explosion permission

EnderDragonEffects >> Enable/Disable ender dragon effect

FireWorks >> Enable/Disable firework on join

FireWorksTrail >> Enable/Disable firework trail

FireWorksPower >> Set firework power

FireWorkAmmount >> Set firework ammoun

FireWorkDetonateAfter >> Detona fireworks after this time

### Permissions:
- User: User permission
- Lighting: Lighting permission
- Explosion: Explosion permission
- Firework: Firework permission
- DragonEffect: DragonEffect permission
- Skin: Skin permission
- Vip: Vip permission
- Staff: Staff permission
- Op: Op permission
- OpWarn: Warning message if OpProtect is disabled and player with OP joins permission
### Commands:
-   ReloadFull: Reload command permission
-   ReloadConfig: Reload config command permission
-   ReloadMessages: Reload messages command permission
-   PageOfHelp: Help page permission
-   SetSpawn: SetSpawn command permission
-   DelSpawn: DelSpawn command permission
-   GoToSpawn: Spawn permission
-   SetSkin: SetSkin permission


