Example of magic system listed there. You can also check following mods that implement their own ability systems using the framework:
[World of Naruto](https://steamcommunity.com/sharedfiles/filedetails/?id=3025338958)
[The Saiyans](https://steamcommunity.com/sharedfiles/filedetails/?id=2768874080)
Here is how do you setup it. 
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
	<!-- we define stat defs for the new ability class -->
	<StatCategoryDef>
		<defName>MyMod_Chakra</defName>
		<label>Chakra</label>
		<displayOrder>61</displayOrder>
		<modExtensions>
			<li Class="TaranMagicFramework.StatDefExtension">
				<isAbilityStatCategory>true</isAbilityStatCategory>
			</li>
		</modExtensions>
	</StatCategoryDef>

	<StatDef Name="MyMod_Stat_Base" Abstract="True">
		<category>MyMod_Chakra</category>
		<cacheable>false</cacheable>
		<showOnPawns>true</showOnPawns>
	</StatDef>

	<StatDef ParentName="MyMod_Stat_Base">
		<defName>MyMod_ChakraNinResistance</defName>
		<label>Ninjutsu damage resistance</label>
		<description>Ninjutsu damage resistance.</description>
		<defaultBaseValue>0</defaultBaseValue>
		<minValue>0</minValue>
		<maxValue>0.5</maxValue>
		<hideAtValue>0</hideAtValue>
		<toStringStyle>PercentOne</toStringStyle>
	</StatDef>

	<StatDef ParentName="MyMod_Stat_Base">
		<defName>MyMod_ChakraGenResistance</defName>
		<label>Genjutsu damage resistance</label>
		<description>Genjutsu damage resistance.</description>
		<defaultBaseValue>0.1</defaultBaseValue>
		<minValue>0</minValue>
		<maxValue>0.95</maxValue>
		<hideAtValue>0</hideAtValue>
		<toStringStyle>PercentOne</toStringStyle>
	</StatDef>

	<StatDef ParentName="MyMod_Stat_Base">
		<defName>MyMod_ChakraDamageMultiplier</defName>
		<label>Chakra damage multiplier</label>
		<description>Chakra damage multiplier.</description>
		<defaultBaseValue>1</defaultBaseValue>
		<hideAtValue>1</hideAtValue>
		<minValue>0</minValue>
		<toStringStyle>PercentOne</toStringStyle>
	</StatDef>

	<StatDef ParentName="MyMod_Stat_Base">
		<defName>MyMod_ChakraCastTimeMultiplier</defName>
		<label>Chakra cast time multiplier</label>
		<description>Chakra cast time multiplier.</description>
		<defaultBaseValue>1</defaultBaseValue>
		<hideAtValue>1</hideAtValue>
		<minValue>0</minValue>
		<toStringStyle>PercentOne</toStringStyle>
	</StatDef>

	<StatDef ParentName="MyMod_Stat_Base">
		<defName>MyMod_NinjutsuCooldownFactor</defName>
		<label>Chakra skill cooldown multiplier</label>
		<description>Chakra skill cooldown multiplier.</description>
		<hideAtValue>1</hideAtValue>
		<defaultBaseValue>1</defaultBaseValue>
		<minValue>0</minValue>
		<toStringStyle>PercentOne</toStringStyle>
	</StatDef>

	<StatDef ParentName="MyMod_Stat_Base">
		<defName>MyMod_MaxChakraEnergyStat</defName>
		<label>Max Chakra energy</label>
		<description>Max Chakra energy.</description>
		<defaultBaseValue>100</defaultBaseValue>
		<minValue>0</minValue>
		<workerClass>TaranMagicFramework.StatWorker_MaxAbilityEnergy</workerClass>
		<toStringStyle>Integer</toStringStyle>
		<modExtensions>
			<li Class="TaranMagicFramework.StatDefExtension">
				<abilityResource>MyMod_ChakraEnergy</abilityResource>
			</li>
		</modExtensions>
	</StatDef>

	<StatDef ParentName="MyMod_Stat_Base">
		<defName>MyMod_NinjutsuXpGain</defName>
		<label>Ninjutsu XP rate gain multiplier</label>
		<description>Ninjutsu XP rate gain multiplier.</description>
		<defaultBaseValue>1</defaultBaseValue>
		<hideAtValue>1</hideAtValue>
		<minValue>0</minValue>
		<toStringStyle>PercentOne</toStringStyle>
	</StatDef>

	<StatDef ParentName="MyMod_Stat_Base">
		<defName>MyMod_ChakraCostFactor</defName>
		<label>Chakra energy usage multiplier</label>
		<description>Chakra energy usage multiplier.</description>
		<hideAtValue>1</hideAtValue>
		<defaultBaseValue>1</defaultBaseValue>
		<minValue>0</minValue>
		<toStringStyle>PercentOne</toStringStyle>
	</StatDef>

	<StatDef ParentName="MyMod_Stat_Base">
		<defName>MyMod_ChakraRegenFactor</defName>
		<label>Chakra energy regen rate multiplier</label>
		<description>Chakra energy regen rate multiplier.</description>
		<defaultBaseValue>1</defaultBaseValue>
		<hideAtValue>1</hideAtValue>
		<minValue>0</minValue>
		<workerClass>TaranMagicFramework.StatWorker_AbilityEnergyRate</workerClass>
		<toStringStyle>PercentOne</toStringStyle>
		<modExtensions>
			<li Class="TaranMagicFramework.StatDefExtension">
				<abilityResource>MyMod_ChakraEnergy</abilityResource>
			</li>
		</modExtensions>
	</StatDef>

	<TaranMagicFramework.AbilityClassDef>
		<defName>MyMod_NinjutsuClass</defName>
		<label>My Ninjutsu</label>
		<abilityResource>MyMod_ChakraEnergy</abilityResource>
		<usesXPSystem>true</usesXPSystem>
		<maxLevel>20</maxLevel>
		<abilityTrees>
			<li>MyMod_BasicNinjutsuTree</li>
		</abilityTrees>
		<xpGainMultiplierStat>MyMod_NinjutsuXpGain</xpGainMultiplierStat>
		<cooldownTicksMultiplierStat>MyMod_NinjutsuCooldownFactor</cooldownTicksMultiplierStat>
	</TaranMagicFramework.AbilityClassDef>
	
	<TaranMagicFramework.AbilityResourceDef>
		<defName>MyMod_ChakraEnergy</defName>
		<label>Chakra</label>
		<baseEnergyGainPerTick>0.007</baseEnergyGainPerTick>
		<maxEnergyStat>MyMod_MaxChakraEnergyStat</maxEnergyStat>
		<energyRegenMultiplierStat>MyMod_ChakraRegenFactor</energyRegenMultiplierStat>
		<energyUsageMultiplierStat>MyMod_ChakraCostFactor</energyUsageMultiplierStat>
	</TaranMagicFramework.AbilityResourceDef>
	
	<TaranMagicFramework.AbilityTreeDef>
		<defName>MyMod_BasicNinjutsuTree</defName>
		<label>Basic Ninjutsu</label>
		<unlockedByDefault>true</unlockedByDefault>
		<backgroundTexPath>UI/Backgrounds/MyMod_BasicNinjutsuBG</backgroundTexPath>
		<iconTexPath>UI/Icons/MyMod_BasicNinjutsuIcon</iconTexPath>
	</TaranMagicFramework.AbilityTreeDef>
	
	<ThingDef ParentName="BaseBullet">
		<defName>MyMod_ChakraDart_Projectile</defName>
		<label>chakra dart</label>
		<graphicData>
			<texPath>Things/Projectiles/MyMod_ChakraDart</texPath>
			<graphicClass>Graphic_Single</graphicClass>
		</graphicData>
		<projectile>
			<damageDef>Bullet</damageDef>
			<damageAmountBase>5</damageAmountBase>
			<speed>50</speed>
		</projectile>
	</ThingDef>
	
	<TaranMagicFramework.AbilityDef>
		<defName>MyMod_ChakraDart</defName>
		<label>chakra dart</label>
		<description>Fires a small dart of concentrated chakra.</description>
		<abilityClass>TaranMagicFramework.Ability</abilityClass>
		<abilityTrees>
			<li>MyMod_BasicNinjutsuTree</li>
		</abilityTrees>
		<abilityTiers>
			<li>MyMod_ChakraDart_Tier1</li>
		</abilityTiers>
		<uiSkillIcon>UI/Icons/Abilities/MyMod_ChakraDartIcon</uiSkillIcon>
		<uiPosition>(0.1, 0.2)</uiPosition>
		<showWhenDrafted>true</showWhenDrafted>
		<showWhenNotDrafted>false</showWhenNotDrafted>
	</TaranMagicFramework.AbilityDef>
	
	<TaranMagicFramework.AbilityTierDef>
		<defName>MyMod_ChakraDart_Tier1</defName>
		<label>chakra dart (Tier 1)</label>
		<description>A basic chakra projectile. Deals 5 damage.</description>
		<iconTexPath>UI/Icons/Abilities/MyMod_ChakraDartIcon_Tier1</iconTexPath>
		<acquireRequirement>
			<minLevel>1</minLevel>
		</acquireRequirement>
		<energyCost>5</energyCost>
		<cooldownTicks>90</cooldownTicks>
		<castDurationTicks>30</castDurationTicks><!-- Overall time pawn is busy casting. -->
		<xpGainOnCast>2</xpGainOnCast>
		<targetingParameters><!--Overall ability targeting parameters. -->
			<canTargetPawns>true</canTargetPawns>
			<canTargetBuildings>true</canTargetBuildings>
			<canTargetSelf>false</canTargetSelf><!-- <canTargetLocations>true</canTargetLocations> --><!-- If the ability could target a point on the ground -->
		</targetingParameters><!--
            Overall ability effect radius (e.g., max range to target a location if canTargetLocations is true).
            If a verb is used (like below), the verb's 'range' takes precedence for the verb's action.
        --><!-- <effectRadius>25</effectRadius> --><!--
            Overall Line of Sight requirement for the ability.
            A verb might have its own, more specific LoS check.
        --><!-- <requireLineOfSight>true</requireLineOfSight> -->
		<verbProperties>
			<li Class="TaranMagicFramework.VerbPropertiesAbility">
				<verbClass>TaranMagicFramework.Verb_ShootAbility</verbClass>
				<label>cast chakra dart</label>
				<hasStandardCommand>true</hasStandardCommand>
				<defaultProjectile>MyMod_ChakraDart_Projectile</defaultProjectile>
				<!-- Verb-specific range. For shooting, this is the crucial range. -->
				<range>25</range>
				<!-- Verb-specific warmup (e.g., aiming time). Distinct from castDurationTicks. -->
				<warmupTime>0.5</warmupTime>
				<soundCast>Shot_ChargeBlaster</soundCast>
				<commandIcon>UI/Icons/Abilities/MyMod_ChakraDartIcon_Tier1</commandIcon>
				<!-- Most verbs (like Verb_ShootAbility) handle their own LoS checks. -->
				<!-- <requireLineOfSight>true</requireLineOfSight> -->
				<!-- Usually not needed here if verb handles it. -->
			</li>
		</verbProperties>
		<jobDef>TMF_CastAbility</jobDef>
		<violent>true</violent>
	</TaranMagicFramework.AbilityTierDef>
</Defs>

Example 2: "Aura of Vigor"
This example showcases a self-buff that applies a hediff, provides stat offsets, and has a duration.
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
	<HediffDef>
		<defName>MyMod_AuraOfVigorHediff</defName>
		<label>aura of vigor</label>
		<hediffClass>HediffWithComps</hediffClass>
		<defaultLabelColor>(0.6, 0.8, 0.3)</defaultLabelColor>
		<isBad>false</isBad>
		<comps>
			<li Class="HediffCompProperties_Disappears">
				<disappearsAfterTicks>1800</disappearsAfterTicks><!-- 30 seconds -->
			</li>
		</comps>
		<stages>
			<li>
				<statOffsets>
					<MoveSpeed>0.5</MoveSpeed>
					<WorkSpeedGlobal>0.2</WorkSpeedGlobal>
				</statOffsets>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>0.1</offset>
					</li>
				</capMods>
			</li>
		</stages>
	</HediffDef>
	
	<TaranMagicFramework.AbilityDef>
		<defName>MyMod_AuraOfVigor</defName>
		<label>aura of vigor</label>
		<description>Empowers the caster with enhanced speed and vitality for a short duration.</description>
		<abilityClass>TaranMagicFramework.Ability</abilityClass>
		<abilityTrees>
			<li>MyMod_BasicNinjutsuTree</li>
		</abilityTrees>
		<abilityTiers>
			<li>MyMod_AuraOfVigor_Tier1</li>
		</abilityTiers>
		<uiSkillIcon>UI/Icons/Abilities/MyMod_AuraOfVigorIcon</uiSkillIcon>
		<uiPosition>(0.3, 0.5)</uiPosition>
		<showWhenDrafted>true</showWhenDrafted>
		<showWhenNotDrafted>true</showWhenNotDrafted>
	</TaranMagicFramework.AbilityDef>
	
	<TaranMagicFramework.AbilityTierDef>
		<defName>MyMod_AuraOfVigor_Tier1</defName>
		<label>aura of vigor</label>
		<description>Increases movement, work speed, and manipulation for 30 seconds.</description>
		<iconTexPath>UI/Icons/Abilities/MyMod_AuraOfVigorIcon_Tier1</iconTexPath>
		<acquireRequirement>
			<minLevel>3</minLevel>
			<requiresAbilities>
				<li>MyMod_ChakraDart</li>
			</requiresAbilities>
		</acquireRequirement>
		<energyCost>20</energyCost>
		<cooldownTicks>1800</cooldownTicks>
		<castDurationTicks>60</castDurationTicks>
		<hediffProps>
			<hediff>MyMod_AuraOfVigorHediff</hediff>
			<onTarget>false</onTarget><!-- onTarget: false means this hediff applies to the caster, not a target. -->
			<durationTicks>1800</durationTicks>
		</hediffProps>
		<durationTicks>1800</durationTicks><!-- Duration the ability itself is considered "active" -->
		<targetingParameters>
			<canTargetSelf>true</canTargetSelf>
		</targetingParameters>
		<jobDef>TMF_CastAbility</jobDef>
		<violent>false</violent>
	</TaranMagicFramework.AbilityTierDef>
	
</Defs>

Example 3: "Debilitating Wave" (Ranged AOE Hediff Aura)
This example creates an ability that targets a location and applies a hediff to pawns in an area around that location.
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
	<HediffDef>
		<defName>MyMod_WeakenedStateHediff</defName>
		<label>weakened</label>
		<hediffClass>HediffWithComps</hediffClass>
		<defaultLabelColor>(0.9, 0.5, 0.5)</defaultLabelColor>
		<isBad>true</isBad>
		<comps>
			<li Class="HediffCompProperties_Disappears">
				<disappearsAfterTicks>1200</disappearsAfterTicks>
			</li>
		</comps>
		<stages>
			<li>
				<label>minorly weakened</label>
				<statOffsets>
					<MeleeHitChance>-0.1</MeleeHitChance>
					<ShootingAccuracyPawn>-0.1</ShootingAccuracyPawn>
				</statOffsets>
				<capMods>
					<li>
						<capacity>Moving</capacity>
						<offset>-0.15</offset>
					</li>
				</capMods>
			</li>
		</stages>
	</HediffDef>
	
	<TaranMagicFramework.AbilityDef>
		<defName>MyMod_DebilitatingWave</defName>
		<label>debilitating wave</label>
		<description>Unleashes a wave of negative energy at a target location, weakening foes caught within.</description>
		<abilityClass>TaranMagicFramework.Ability</abilityClass><!-- Ability class. You can make your own ability class to add additional logic -->
		<abilityTrees>
			<li>MyMod_BasicNinjutsuTree</li>
		</abilityTrees>
		<abilityTiers>
			<li>MyMod_DebilitatingWave_Tier1</li>
		</abilityTiers>
		<uiSkillIcon>UI/Icons/Abilities/MyMod_DebilitatingWaveIcon</uiSkillIcon>
		<uiPosition>(0.5, 0.2)</uiPosition>
		<showWhenDrafted>true</showWhenDrafted>
	</TaranMagicFramework.AbilityDef>
	
	<TaranMagicFramework.AbilityTierDef>
		<defName>MyMod_DebilitatingWave_Tier1</defName>
		<label>debilitating wave</label>
		<description>Weakens enemies in a 3-tile radius area, reducing their combat effectiveness.</description>
		<iconTexPath>UI/Icons/Abilities/MyMod_DebilitatingWaveIcon_Tier1</iconTexPath>
		<acquireRequirement>
			<minLevel>5</minLevel><!-- will be acquired automatically at 5 level of its ability class -->
			<requiresAbilities>
				<li>MyMod_AuraOfVigor</li><!-- will be acquired automatically if this ability is added already -->
			</requiresAbilities>
		</acquireRequirement>
		<energyCost>30</energyCost><!-- consumes 30 Chakra -->
		<cooldownTicks>2400</cooldownTicks><!-- 40 seconds -->
		<castDurationTicks>90</castDurationTicks><!-- 1.5 seconds -->
		<hediffProps>
			<hediff>MyMod_WeakenedStateHediff</hediff>
			<onTarget>true</onTarget><!-- Indicates the hediff applies to the target(s) of the ability -->
			<durationTicks>1200</durationTicks><!-- it will make the hediff last 20 seconds, providing it has HediffCompProperties_Disappears -->
		</hediffProps>
		<effectRadius>15</effectRadius><!-- range of targeting area -->
		<AOERadius>3.0</AOERadius>
		<targetingParameters>
			<canTargetPawns>true</canTargetPawns>
			<canTargetLocations>true</canTargetLocations>
			<canTargetSelf>false</canTargetSelf>
		</targetingParameters>
		<requireLineOfSight>true</requireLineOfSight><!-- Line of sight from caster to the *center* of the targeted AOE -->
		<jobDef>TMF_CastAbility</jobDef><!-- Job def that performs the casting job. You can override it with your own JobDef -->
		<violent>true</violent><!-- Considered a hostile action -->
	</TaranMagicFramework.AbilityTierDef>
	
	<!-- Granting the Debilitating Wave ability -->
	<GeneDef>
		<defName>MyMod_DebilitatingAffinityGene</defName>
		<label>debilitating affinity</label>
		<description>Allows learning debilitating wave.</description>
		<iconPath>UI/Icons/Genes/MyMod_DebilitatingAffinity</iconPath>
		<modExtensions>
			<li Class="TaranMagicFramework.AbilityExtension"><!-- this extension can grant abilities, unlock classes or trees -->
				<abilityClasses>
					<li>MyMod_NinjutsuClass</li>
				</abilityClasses>
				<abilityTrees>
					<li>MyMod_BasicNinjutsuTree</li>
				</abilityTrees>
				<abilitiesToLearn>
					<li>
						<ability>MyMod_DebilitatingWave</ability>
						<level>0</level>
					</li>
				</abilitiesToLearn>
			</li>
		</modExtensions>
	</GeneDef>
	
</Defs>