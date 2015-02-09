### weapons_maxclip.sma
The plugin uses this technique to prevent CS perform reload action and thus achieves custom max clip

# Mechanism Details
## Ham_Item_PostFrame
In this hook, we catch the moment when a player is pressing IN_RELOAD and both the player and the weapon are ready(NextAttack <= 0.0). And block it by unmask the IN_RELOAD of the player's pev_button

`
set_pev(_player_, pev_button, _button_ & ~IN_RELOAD)
`

In addition, if the player is also pressing IN_ATTACK or IN_ATTACK2(if secondary attack presents), we should do nothing. For CS default setting is that players will not reload if the triggered is pulled; not even if the clip is already empty.

## FM_UpdateClientData
The reload routine is blocked by Item_PostFrame but the client-side animation is still played and even played before the server call the reload routine.
So the solution is that let server fake client data and trick client side that the weapon is not ready to perform any action.

`
set_cd(_cd_, CD_flNextAttack, 0.1)
`

But note that blocking sending fake data to client means no animation is played, including weapon fire animation( and weapon sound). This makes the solution a bit imperfect. Another trick can solve this problem but sadly come with higher cost. The best solution so far is block animations only for some frames instead of every frame with weapon of a full clip.