`Scientist` - The type of role to which the rp-name will be set, the list of roles is [here](https://github.com/MrAfitol/RPName/wiki/RoleType). (A role can only be one of its kind, if you have 2 of the same role type in the list it will cause an error)

`%HumanName%` - Random name specified in configs in parameter `human_name`

`%NickName%` - The player's name, for example if the player's name is `Name` then this tag will be replaced by `Name`

`%RandNum%` - Generated number, for example `47693`

```yml
# List of roles and their display names. (%HumanName% - Rp-name of the player, %NickName% - Nickname of the player, %RandNum% - Generated random number)
class_name:
  Scientist: Dr. %HumanName% %NickName%
```
Result:

![image](https://user-images.githubusercontent.com/76150070/230757911-a904f699-5746-4941-9b8f-b49984be0766.png)