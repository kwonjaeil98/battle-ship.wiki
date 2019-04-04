Existing Documentation
DeploymentController.vb
•	3-6: Summary of module.
•	32-39:
o	32-34: Summary of Sub HandleDeploymentInput().
o	35-39: Description of what the sub statement involves. Selecting ships, selecting direction, randomising deployment locations.
•	77-84:
o	77-80: Summary of Sub DoDeployClick().
o	81-84: Description of what the sub statement does. Deploys selected ship to mouse click location on grid in selected direction.
•	90: Documentation of calculating mouse click location within grid.
•	97: Documentation of deploying ship at mouse click location.
•	108-111: Summary of Sub DrawDeployment().
•	115: Documentation stating that the following code draws Left/Right and Up/Down buttons.
•	126: Documentation stating that the following code draws ships.
•	155-158:
o	155-157: Summary of Function GetShipMouseIsOver().
o	158: Documentation stating return values of function.

DiscoveryController.vb
•	3-5: Summary of module.
•	8-14:
o	8-10: Summary of Sub HandleDiscoveryInput().
o	11-14: Description stating that escape button opens menu and clicking attacks a location.
•	25-27: Summary of Sub DoAttack().
•	33: Documentation of calculating mouse click location within grid.
o	(Same as line 90 of DeploymentController.vb)
•	45-47: Summary of Sub DrawDiscovery().

EndingGameController.vb
•	3-6: Summary of module.
•	10-12: Summary of Sub DrawEndOfGame().
•	37-40: Summary of Sub HandleEndOfGameInput().



GameController.vb
•	3-7: Summary of module.
•	18-23:
o	18-21: Summary of Property CurrentState().
o	22: Documentation of current states value.
o	23: Documentation stating return values of the property.
•	30-34:
o	30-32: Summary of Property HumanPlayer().
o	31: Value of human player.
o	32: Return value of human player.
•	41-45:
o	41-43: Summary of Property ComputerPlayer().
o	44: Value of computer player.
o	45: Return value of computer player.
•	53: Documentation explaining that player closes game through main menu.
•	56: Documentation stating that player views main menu.
•	60-65:
o	60-62: Summary of Sub StartGame().
o	63-65: Documentation stating that computer player is generated based on _aiSetting.
•	69: Documentation stating that the following code creates the game.
•	72: Documentation stating that the following code creates the players.
•	91-93: Summary of Sub EndGame().
•	101-106:
o	101-104: Summary of Sub GridChanged(ByVal sender AsObject, ByVal args as EventArgs).
o	105-106: Documentation stating what the parameters are.
•	132-139:
o	132-134: Summary of Sub AttackCompleted(ByVal sender AsObject, ByVal result As AttackResult).
o	135-136: Documentation stating what the parameters are.
o	137-139: Description of what the sub statement does. Displays a message, plays sound and redraws screen.
•	179-186:
o	179-182: Summary of Sub EndDeployment().
o	183-186: Description of sub, stating that the sub addsplayers to game before switching state.
•	188: Stating that players are deployed.
•	195-202:
o	195-197: Summary of Sub Attack(ByVal row As Integer, ByVal col As Integer).
o	198-199: Documentation stating what the parameters are.
o	200-202: Description stating that the sub checks the attack results after attack is complete.
•	
•	209-214:
o	209-211: Summary of Sub AIAttack().
o	212-214: Description stating that the sub checks the attack results after attack is complete.
•	221-228: 
o	221-224: Summary of Sub CheckAttackResult(ByVal result As AttackResult).
o	225-226: Documentation stating what the parameters are.
o	227-228: Description stating that the AI player will attack if result is switched to AI player.
•	238-245:
o	238-240: Summary of Sub HandleUserInput().
o	241-245: Description stating what the sub statement does.
•	247: Reads incoming input events.
•	270-275:
o	270-272: Summary of Sub DrawScreen().
o	273-275: What is drawn depends on the state of the game.
•	301-305: 
o	301-304: Summary of Sub AddNewState(ByVal state As GameState).
o	305: Documentation stating what the parameters are.
•	311-314:
o	311-313: Summary of Sub SwitchState(ByVal newState As GameState).
o	314: Documentation stating what the parameters are.
•	320-322: Summary of Sub EndCurrentState().
•	327-330:
o	327-329: Summary of Sub SetDifficulty(ByVal setting As AIOption).
o	330: Documentation stating what the parameters are.

GameLogic.vb
•	3: Opens a new Graphics Window.
•	6: Load resources.
•	11: Game loop.
•	19: Free Resources and Close audio, to end the program.

GameResources.vb
•	14: Documentation stating that the following code loads the background images.
•	19: Documentation stating that the following code loads the deployment images.
•	26: Documentation stating that the following code loads the ship images.
•	33: Documentation stating that the following code loads the explosion images.
•	53-57:
o	53-55: Summary of Function GameFont(ByVal font As String) As Font.
o	56: Documentation stating what the parameters are.
o	57: Return value of game font.
•	63-67:
o	63-65: Summary of Function GameImage(ByVal image As String) As Bitmap.
o	66: Documentation stating what the parameters are.
o	67: Return value of game image.
•	73-77:
o	63-65: Summary of Function GameSound(ByVal sound As String) As SoundEffect.
o	66: Documentation stating what the parameters are.
o	67: Return value of game sound.
•	83-87:
o	63-65: Summary of Function GameMusic(ByVal music As String) As Music.
o	66: Documentation stating what the parameters are.
o	67: Return value of game music.
•	105-108: Summary of Sub LoadResources().

GameState.vb
•	1-5 Summary of Enum GameState.
•	This page contains a summary of each value in the GameState enum.

HighScoreController.vb
•	4-9:
o	4-6: Summary of module.
o	7-9: Remark about data being saved to file.
•	14-17: Summary of Structure Score.
•	22-26:
o	22-24: Summary of Function CompareTo.
o	25: Documentation stating what the parameters are.
o	26: Return a value that decides the sort order.
•	40-49:
o	40-42: Summary of Sub LoadScores().
o	43-49: Remark showing format of the sub.
•	78-87:
o	78-80: Summary of Sub SaveScores().
o	81-87: Remark showing format of the sub.
•	104-106: Summary of Sub DrawHighScores().
•	132-135:
o	132-134: Summary of Sub HandleHighScoreInput().
o	135: Empty remark section.
•	142-148:
o	142-144: Summary of Sub ReadHighScore().
o	145: Documentation stating what the parameters are.
o	146-148: Remark stating that the sub checks verification of high score.
MenuController.vb
•	3-7: Summary of module.
•	51-53: Summary of Sub HandleMainMenuInput().
•	58-60: Summary of Handle SetupMenuInput().
•	70-75:
o	70-72: Summary of Sub HandleGameMenuInput().
o	73-75: Remark regarding menu options.
•	80-86:
o	80-82: Summary of Function HandleMenuInput.
o	83-85: Documentation stating what the parameters are.
o	86: Return value of function.
•	112-114: Summary of Sub DrawMainMenu().
•	122-124: Summary of Sub DrawGameMenu().
•	132-137:
o	132-134: Summary of Sub DrawSettings().
o	135-137: Remark.
•	146-149:
o	146-148: Summary of Sub DrawButtons().
o	Documentation stating what the parameters are.
•	154-164:
o	154-156: Summary of Sub DrawButtons(more parameters than previous DrawButtons).
o	157-159: Documentation stating what the parameters are.
o	160-164: Remark.
•	188-192:
o	188-190: Summary of Function IsMouseOverButton().
o	191: Documentation stating what the parameters are.
o	192: Return value of function.
•	197-203:
o	197-199: Summary of Function IsMouseOverButton(more parameters than previous).
o	200-202: Documentation stating what the parameters are.
o	203: Return value.
•	211-215:
o	211-213: Summary of Sub PerformMenuAction().
o	214-215: Documentation stating what the parameters are.
•	227-230
o	227-229: Summary of Sub PerformMainMenuAction().
o	230: Documentation stating what the parameters are.
•	244-247:
o	244-246: Summary of Sub PerformSetupMenuAction().
o	247: Documentation stating what the parameters are.
•	261-264:
o	261-263: Summary of Sub PerformGameMenuAction().
o	Documentation stating what the parameters are.
UtilityFunctions.vb
•	1-4: Summary of module.
•	37-44:
o	37-39: Summary of Function IsMouseInRectangle().
o	40-43: Documentation stating what the parameters are.
o	Return value.
•	62-67:
o	62-64: Summary of Sub DrawField().
o	65-67: Documentation stating what the parameters are.
•	72-76:
o	72-74: Summary of Sub DrawSmallField().
o	75-76: Documentation stating what the parameters are.
•	86-99:
o	86-88: Summary of Sub DrawCustomField().
o	89-99: Documentation stating what the parameters are.
•	174-178:
o	174-176: Summary of Property Message().
o	177: Value.
o	178: Return value.
•	188-190: Summary of Sub DrawMessage().
•	195-197: Summary of Sub DrawBackground().
