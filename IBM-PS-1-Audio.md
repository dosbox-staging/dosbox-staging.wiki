# Background

The PS/1 Audio Card was released in 1990 by IBM exclusively for the IBM PS/1 line of computers. 

![PS/1 Card](http://www.pixelatedarcade.com/pictures/TechAttribute/106/picture_07c1-ibm-ps-1-audio-card.jpg)

The card provided 3-voice sound along with a noise channel and an 8-bit DAC for digital sounds. The sound quality of the card was very similar to that of the IBM PCjr and Tandy 1000 computers. -- [pixelatedarcade](http://www.pixelatedarcade.com/tech_attributes/overview/ibm-ps1-audio-card)

The card's Programmable Sound Generator (PSG) is identical to the Texas Instruments SN76496 used in the IBM PCjr, but with a different input clock rate. For an in-depth comparison of the different incarnations of this chip and how it was used in various machines, see Nerdy Pleasure's [thorough write-up](http://nerdlypleasures.blogspot.com/2015/10/the-journey-of-pcjrtandy-sound-chip.html). 

Support for the PS/1 Audio device in DOSBox was [authored](https://www.vogons.org/viewtopic.php?p=132826#p132826) by jmk in 2008, and the patch has been carried forward into several forks including DOSBox Daum and DOSBox-X.

# Configuration Setting

By default, the PS/1 Audio card is disabled.  Turn it on using the following:

``` ini
[speaker]
ps1audio = on
```

# Supported Games

Game's known to have decent PS/1 Audio music and DAC sound effects include:

- BattleTech: The Crescent Hawks’ Revenge
- Castle of Dr. Brain
- Conquests of the Longbow: The Legend of Robin Rood
- The Dagger of Amon Ra
- Freddy Pharkas: Frontier Pharmacist
- Galleons of Glory: The Secret Voyage of Magellan
- Hoyle Classic Card Games
- King’s Quest V and VI
- Leather Goddesses of Phobos! 2
- Leisure Suit Larry 1, 5, and 6
- Lost Secret of the Rainforest
- The Manhole: New and Enhanced
- Mixed Up Fairy Tales
- Pepper’s Adventures in Time
- Police Quest 3 and In Pursuit of the Death Angel
- Prince of Persia 1 and 2
- Quest for Glory I (1992) and 2
- Roberta Williams’ Mixed-Up Mother Goose
- Shanghai II: Dragon’s Eye
- Silpheed version 3.2
- Space Quest I (1991) and IV
- The Treehouse

## More Game Lists

Note that many games claim PS/1 support, but do not include extensive music scores and effects. 

 - http://www.pixelatedarcade.com/tech_attributes/ibm-ps1-audio-card
 - https://www.mobygames.com/attribute/sheet/attributeId,86/offset,0/p,2/so,1a/

If you come across more games that have music and effects, please add them to the list. Thank you!


