##      Many thanks to Ike3 for updating and improving Playerbots! 👍 
### Thanks also go to all who helped by testing & bug reporting, and by just sharing their thoughts on this project!


### This update includes the following:
* 'ads' strategy to drop targets that can bring ads
* 'ranged' and 'close' strategies
* move crowd control abilities to separate strategy 'cc'
* flee with pet in ads strategy
* hunter, warlock: 'pet' strategies
* ra command to remove positive aura (e.g. ra dampen magic)
* Fix sell action do not use item categories (i.e. s food)
* AiPlayerbot.RandomBotQuestIds config parameter (quests that random bots mark as completed and rewarded)
* Attunement for MC & BWL added to the above mentioned parameter
* hibernate, banish and scare beast cc
* mage bots now distribute conjured food/water to nearby bots
* do not taunt from other tanks
* distribute healers among party members move evenly
* 'behind' strategy to make melee bots attack from behind
* group chat filter (e.g. @Group1, @Group2-3, @group7-)
* Skip healers with no mana when distributing heals on party
* Initial support for stances (aka combat formations)
* Fix warrior do not do sunder armor more than 5 times
* rewrite paladin blessings (paladins buff according to target class)
* 'dps aoe' strategy to evenly distribute dps
* calculate threat as percent from tank threat
* @Ranged and @melee chat filters
* near, tank, turnback, behind stances
* flee to tank only if enemy is close
* do not mount if master is far away
* 'queue' prefix to queue chat commands in 1 sec per bot
* Improve movement precision
* Improve bots actions speed
* Low level healer bots will cast offensive spells if not in group
* All Paladins use Devotion Aura at low level
* All Paladins use BoM until level 14 (Healers will use BoW after 14, Tanks will use BoK if available)
* Random Bots in player's guild won't be randomised (keep their lvl/gear/inventory) **if they have rank "Member" or higher** (they will replenish their food/potions instead)
* Fixed bots changing talent tree on randomise (they still will redistribute talents, but should use the same talent tree as a base)
* Random Bots will save money on randomise and get a little extra each time they are revived/randomised
* Other minor updates...

## Feel free to report any bugs/suggestions [here](https://github.com/celguar/mangosbot-bots/issues)