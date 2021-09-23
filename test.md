useful to know stuff for modding wargame

---make deprec units show up

I recreate these EXACT steps and I able to successfully make the Type-80-II appear and switch it over to BLUFOR:
In the TUniteAuSolDescriptor
1. ShowInMenu set to True
2. Added property value UnitTypeTokens, filled the list with one random spec with a LocalisationHash type.
In the TTypeUnitModuleDescriptor
3. Added property value Filters, which is filled as such:
 3a. Add a new entry to the list of Map type
 3b. In the two fields, first one should be Int32, the second one should be List
 3c. Repeat the operation until you have 4 entries in the Filters list
 3d. Number each Int32 field from 1 to 4.
 3e. Fill each list appropriately with LocalisationHash type entries, I personally followed the same ones as the chinese Type 59

4. Save your changes in the modding suite and go see if the unit appeared in game.

---weapon AP

TAmmunition > Arme

0= small arms, 10% dmg vs 1 armor
1= hmg; 50% dmg vs 1 armor
3= HE


5-34= 1-30AP for KE
35-64= 1-30AP for HEAT
For 30+ AP use HEAT * HE = anti-ship AP.

---where armor is

tmoduleselector > TModernWarfareDamageModuleDescriptor > CommonDamageDescriptor > TblindageProperties

common armor values 

inf 73751 (2)
? (3)
0 73728 (4)
1 73616
2 73615
3 73679
4 73917
5 73678
6 73947
7 73955
8 74430
9 74927
10 73986
11 73968
12 73992
13 74668
14 74963
15 74429
16 75386
17 76297
18 76290
19 75299
20 75195
21 76766
22 76864
23 75306
24
25

---common armor combinations

54754: 1/1/1/0
	19677: wheel
53430: 1/1/1/1
	19219
53401: 2/1/1/1
	53557: 2/1/1/0
	54158: 2/2/1/1
		19143 damage module



---change unit to transport
1. create transporter module on desired unit.
	Tablestring: transporter
	ObjectReference: Tmoduleselector
		18863 inf transport, no bonus unload damage???
		27329 landing boat
		27675 presumably heli transport, extra damage to inf if dead.
2. CompanyUnit > CompanyDescriptor > Modules > ModernWarfareOderable > default = 53758
3. CompanyUnit > CompanyDescriptor > Modules 
		create TransporterCompany; 53756
4. Label > IsTransporter = True


---tmodernwarfareorderablemoduledescriptor


---vision

poor tank optics: 18851
	18618
poor land poor air: 18883
	18618
poor land med air: 27673
	27674
poor land ex air: 18617

medium optics: 18646
	18647
Medium tank optics: 18905
	scanner: 18647
medium land good air (AA heli med): 28181
	27759	
med land ex air: 22609
	18647
Medium land med air: 19079
	18647
good land poor air: 18841
	18842
good land med air: 27472
	18842	
good land good air: 27721
	27722
very good land poor air: 18738
	18739	
very good land med air: 24849

med heli: 27758
27759
good helicopter:27721
27722
very good helicopter

exceptional helicotper

exceptional land air: 27768
	27769
Exceptional land poor air: 21339
	19151

note plane has 40 optics(poor) vs helo?

plane good
plane very good
plane exceptional
plane exceptional+

---stealth

poor stealth: 18589
med-low stealth 1.25: 30281
medium stealth 1.5: 18835
recon inf very good stealth 2.5: 18734

----deck category hash

	marine 23B8605ED9380000
	armored 5C76718B57360E00
	motorized 5E767965E3000000
	mechanized 8BD43C9757360E00
	support DAD77965E3000000
	Airborne 0BB7685ED9380000
	Naval DA24755ED9380000
	
	81E22D4DD9380000 = cate A 1990 (unit filter)
	46E22D4DD9380000 = cate B
	41E22D4DD9380000 = cate C

---common speed
humvee cv speed 90: 21076
tank speed 50: 20245
tank speed 55: 20480
tank speed 75: 20332


---range conversion

PorteeMaximaleHA: 130000 1750m range; 13000 = 1 175m increment
	169000 = 2275m, 78000 = 1050m 
HA: plane
TBH: heli
beateaux: ship

---Dispersion conversion

74.28571429 = 1 spread
35 spread increments
	2600 = 35 spread
	520 = 7 spread
	
	1 spread level increase per 1/8 range increase
		mortar: + 2800 range = +35 dispersion


---common hitroll acc/stab:

60/60: 85781
50/50: 85502
40/5: 85708

---common missile speeds

arkan: 93896
	very fast, very fast
	72800, 52000
	1400, 1000
	
	all speed are x52 compared to real speed.

---deck catetories

3 - LOG
10 - REC
9 - TNK
6 - INF
13 - SUP
8 - VHC
11 - HEL
7 - PLA
12 - NAV

---movement handler (amphib not controlled by mouvementhandler, but in company module?)

if unit can go on water, speed, acceleration, deceleration and etc.
movement types:
1 foot
3 wheeled
5 tracked
6 flying
7 wheeled amphibious
8 tracked amphibious
9 ships

---missile stuff
mounting type 2 = inner

---where is infantry firing effect?
GroupeCombat > TGroupeCombatModuleDescriptor > GfxWeaponModels
	GfxWeaponModel is for the clones
	GfxSecondaryWeaponModel is for the Sergeant
		Actions > (4 effects)
			1 is for primary rifle, 2 is for AT, 3 is for CQC primary, 4 is for MG

---TDeckRulesModifier

121808 = Armored
121809 = Mechanized
121810 = Motorized
121811 = Airborne
121812 = Marine
121813 = Support


---country names and coalition

TCH=Cze
RDA=ddr
RFA=GER
HOL=NL
YUGVAK=entente
REDDRAGONS
BLUEDRAGONS
NLGR=dgc
FINPOL
NSWP=EB

-----TTypeUnit filter related

--- (map 1)

unit types

---categories (map 2)

0C565AD652360E00 = cate A = null (deck constraints)
	81E22D4DD9380000 = cate A 1990 (unit filter)
46E22D4DD9380000 = cate B
41E22D4DD9380000 = cate C

---map 3
what spec decks get it

---map 4
stuff like cluster, nplm

---hash for ciws
4E96450000000000 = good
D672711906000000 = medium

---gdconstanteoriginal

where general parameter of games are.

---AI

fuite_IAstrat =  unit type category for ai 

IA comportement = unit behavior

see the deciphered AI code guide

---Tmodernwarfaresupplydescriptor
21: normal units
22: planes

---fire related

firemodule 42735 is the generic fire; as in non-napalms.

------non everything.ndf stuff

---world.ndfbin
TEuggamemoduleinstanceworldcontrollerdescriptor
	for list of all controller types. 124 total
	
---battlegroup manager

 You cannot add new battle group and you cannot delete one. 
 
---files

430000587\430000609\ZZ_Win.dat
	for battlegroup names
510117427\NDF_Win.dat
	for campaign editing
	
---campaign stuff
ndfscriptingforalternative1
	gives starting point, owned zones, and etc.
	
	are reserve zones the objectives?
ndfscripting
	for all battlegroup and division editing

---dlc files
0: scandi
1:
2:
3: netherland
4: Israel
5: 2KW?
6: double nation pack


---extra tips

do not copy a new unit in mod manager; it will bug out.
	oddly it prevents deprecated units from being restored should you want to change them to new units.
	
	and deleting that new unit will cause entire mod to be destroyed.
	
TypeUnitHintToken; inside TypeUnit module.
	important for plane to show up in the bottom left tab.
	
My unit dont have projectile!
	all missile types dont have TCompositeHappening in the appearancemodel>action section.
	
Regarding MLRS
	the appearance of the model must match the compositeaction it has.
	dont attempt to copy the appearance module directly, it wont work?

make ship stop SEAD
	remove sead missile ship range, but add a anti-ship version clone. guidance to fire and forget.
	
norrlandsjegere has wrong fire animation?
	problem is in tammunition, change it to level 2? puissance? 
	
	
---when you start, make these these the top objects

all suppressiondamageeffects
all selectorconditions