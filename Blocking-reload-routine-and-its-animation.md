### weapons_maxclip.sma
The plugin uses this technique to prevent CS perform reload action and thus achieves custom max clip

# Mechanism Details
## Ham_Item_PostFrame
In this hook, we catch the moment when a player is pressing IN_RELOAD and both the player and the weapon are both ready(NextAttack <= 0.0). And block it by unmask the IN_RELOAD of the player's pev_button

`
set_pev(_player_, pev_button, _button_ & ~IN_RELOAD)
`

In addition, if the player is also pressing IN_ATTACK or IN_ATTACK2, we should do nothing. For CS default setting is that players will not reload if the triggered is pulled; not even if the clip is already empty.