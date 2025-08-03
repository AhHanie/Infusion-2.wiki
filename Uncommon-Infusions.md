# Uncommon Infusions Reference

| Infusion Name | Short Label | Equipment Type | Primary Effect | Stat Bonuses | Notes |
|---------------|-------------|----------------|----------------|---------------|-------|
| **Calming** | calm | All Apparel | Reduces mental break risk | • MentalBreakThreshold: -0.03<br>• MarketValue: +150 | Lower threshold = more stable mood |
| **Cyclic** | cycl | Shield Belts only | Faster shield recharge | • EnergyShieldRechargeRate: +5% (multiplier)<br>• MarketValue: +150 | Requires shield belt equipment |
| **Enduring** | endur | All Apparel | Increases pain tolerance | • PainShockThreshold: +0.1<br>• MarketValue: +150 | Higher threshold before shock |
| **Expanded** | expn | Shield Belts only | Increases shield capacity | • EnergyShieldEnergyMax: +20% (multiplier)<br>• MarketValue: +150 | Requires shield belt equipment |
| **Gathering** | gather | All Apparel | Improves foraging ability | • ForagedNutritionPerDay: +0.3<br>• MarketValue: +150 | Better at finding food while foraging |
| **Impactful** | imp | All Apparel | Increases social presence | • SocialImpact: +0.1<br>• MarketValue: +150 | Better social interactions |
| **Insulating** | insul | Armor (non-utility apparel) | Increases heat damage resistance | • ArmorRating_Heat: +0.15<br>• MarketValue: +150 | Must cover body parts |
| **Muting** | mute | All Apparel | Reduces psychic sensitivity | • PsychicSensitivity: -0.15<br>• MarketValue: +150 | Less affected by psychic effects |
| **Ornate** | orn | All Apparel | Increases wearer's beauty | • PawnBeauty: +0.2<br>• MarketValue: +150 | Makes wearer more attractive |
| **Padded** | pad | Armor (non-utility apparel) | Increases blunt damage resistance | • ArmorRating_Blunt: +0.1<br>• MarketValue: +150 | Must cover body parts |
| **Plated** | plat | Armor (non-utility apparel) | Increases sharp damage resistance | • ArmorRating_Sharp: +0.1<br>• MarketValue: +150 | Must cover body parts |
| **Refreshing** | refr | All Apparel | Faster rest recovery | • RestRateMultiplier: +0.1<br>• MarketValue: +150 | Recovers rest faster while sleeping |
| **Tough** | tough | All Apparel | Increases item durability | • MaxHitPoints: +20% (multiplier)<br>• MarketValue: +150 | Item lasts longer before breaking |
| **Tuning** | tune | All Apparel | Increases psychic sensitivity | • PsychicSensitivity: +0.05<br>• MarketValue: +150 | More affected by psychic effects |
| **Quickening** | quick | All Apparel | Increases movement speed | • MoveSpeed: +0.05<br>• MarketValue: +150 | Moves faster |
| **🔥 Fiery** | fire | Melee Weapons | Applies burn damage on hit | • MarketValue: +8% (multiplier) | **Special:** Hit: 30% chance to deal burn damage for 20% of the damage |
| **Flawless (Melee)** | flawless | Melee Weapons | Faster attack speed | • MeleeWeapon_CooldownMultiplier: -0.12<br>• MarketValue: +8% (multiplier) | Attacks more frequently |
| **Nimble** | nimb | Melee Weapons | Improves dodge chance | • MeleeDodgeChance: +2<br>• MarketValue: +8% (multiplier) | Better at avoiding melee attacks |
| **Sharpened** | sharp | Melee Weapons (Piercer only) | Increases damage | • MeleeWeapon_DamageMultiplier: +0.12<br>• MarketValue: +8% (multiplier) | Only works on piercing weapons |
| **🔥 Spiked** | spk | Melee Weapons (Blunt only) | Reduces blunt damage but adds sharp | • MeleeWeapon_DamageMultiplier: -30% (multiplier)<br>• MarketValue: +8% (multiplier) | **Special:** Hit: deals 60% extra sharp damage. Only works on blunt weapons |
| **🔥 Taunting** | taunt | Melee Weapons | Chance to stun on attack | • MarketValue: +8% (multiplier) | **Special:** Attack: 10% chance to stun target for 10% of damage |
| **🔥 Blunt** | blunt | Ranged Weapons | Converts to blunt damage | • RangedWeapon_DamageMultiplier: -80% (multiplier)<br>• MarketValue: +8% (multiplier) | **Special:** Hit: deals 500% extra blunt damage. Major damage type change |
| **Flawless (Ranged)** | flawless | Ranged Weapons | Faster firing rate | • RangedWeapon_Cooldown: -15% (multiplier)<br>• MarketValue: +8% (multiplier) | Fires more frequently |
| **Stalking** | stalking | Ranged Weapons | Improves hunting stealth | • HuntingStealth: +0.4<br>• MarketValue: +8% (multiplier) | Much better for hunting |
| **Tearing** | tear | Ranged Weapons | Increases damage | • RangedWeapon_DamageMultiplier: +0.1<br>• MarketValue: +8% (multiplier) | Straightforward damage boost |
| **Blocking** | blok | All Weapons | Reduces incoming damage | • IncomingDamageFactor: -0.08<br>• MarketValue: +8% (multiplier) | Defensive bonus while wielding |
| **🔥 Poisonous** | poison | All Weapons | Applies poison on hit | • ToxicResistance: +0.1<br>• MarketValue: +8% (multiplier) | **Special:** Hit: increases toxic buildup by 5% of damage |
| **Featherweight** | fthr | All Equipment | Reduces item weight | • Mass: -50% (multiplier)<br>• MarketValue: +150 | Works on any equipment type |

## Equipment Type Categories

- **All Apparel**: Any wearable item (clothes, armor, accessories)
- **Armor**: Apparel that covers body parts (excludes utility items like belts)
- **Shield Belts**: Specifically energy shield belt equipment
- **Melee Weapons**: Close combat weapons
- **Ranged Weapons**: Projectile weapons
- **All Weapons**: Both melee and ranged weapons
- **All Equipment**: Any item that can be infused

## Special Effects

Infusions marked with 🔥 have special on-hit effects in addition to their stat bonuses. These effects trigger when the weapon/item is used in combat.

## Stat Bonus Types

- **Offset**: Flat numerical bonus added to the stat
- **Multiplier**: Percentage increase/decrease to the stat
  - Positive multipliers increase the stat
  - Negative multipliers decrease the stat (faster/better for things like cooldowns)

## Notable Differences from Common Infusions

- **Higher Values**: Uncommon infusions generally provide 2-4x the bonus of common infusions
- **Special Effects**: Many uncommon infusions have on-hit effects that trigger during combat
- **Higher Market Value**: Base market value bonus is +150 for apparel/equipment and +8% for weapons
- **More Specialized**: Some infusions only work on specific weapon types (piercer, blunt)