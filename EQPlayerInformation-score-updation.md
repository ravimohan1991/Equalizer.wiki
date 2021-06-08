# Objective
To be able to update the player [score](https://github.com/ravimohan1991/Equalizer/blob/f6133dfda3f526cb2efeb19b9de05e937258e36a/Classes/EQPlayerInformation.uc#L65) in ```EQPlayerInformation``` class for the PPH computations.

# Reason
When the player decides to spectate, their score is set to zero (excerpt from PlayerController.uc)
```UnrealScript
//active player wants to become a spectator
function BecomeSpectator()
{
	if (Role < ROLE_Authority)
		return;

	if ( !Level.Game.BecomeSpectator(self) )
		return;

	if ( Pawn != None )
		Pawn.Died(self, class'DamageType', Pawn.Location);

	if ( PlayerReplicationInfo.Team != None )
		PlayerReplicationInfo.Team.RemoveFromTeam(self);
	PlayerReplicationInfo.Team = None;
	PlayerReplicationInfo.Score = 0;
	PlayerReplicationInfo.Deaths = 0;
	PlayerReplicationInfo.GoalsScored = 0;
	PlayerReplicationInfo.Kills = 0;
	ServerSpectate();
	BroadcastLocalizedMessage(Level.Game.GameMessageClass, 14, PlayerReplicationInfo);

	ClientBecameSpectator();
}
```
As you can notice, the information (the one that Equalizer intercepts) is broadcasted after the score, deaths and kills etc are reset. This greatly hinders the PPH calculation which is done _after_ the broadcasted message has been intercepted by Equalizer (see this [commit](https://github.com/ravimohan1991/Equalizer/commit/544c5dd7f81592cfbf9f3e91855513e0617bf553)).

# Resolution
We update the EQPlayerInformation score, manually, each time the player is awarded points, for instance when they kill/suicide (see [here](https://github.com/ravimohan1991/Equalizer/blob/f6133dfda3f526cb2efeb19b9de05e937258e36a/Classes/Equalizer.uc#L440-L458)).

# Caveat
As of now, I haven't been able to find a suitable way to hook into the event when player captures the flag _after_ they have been awarded for that action. So when player captures a flag, and decides to spectate, there is no way to update the score (except that spectate means player has to commit suicide which in turn will update the score).