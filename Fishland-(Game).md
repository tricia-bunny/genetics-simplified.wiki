**Fishland** is a game recording the travels of [Hope the Fish](https://github.com/tricia-bunny/genetics-simplified/wiki/Hope-the-Fish). 
## Peach Springs Adventure
Your kingdom? Seriously?
Press enter to continue.
You decide to go either to the forest or plain.
But which one?
### If forest:
You and your team go towards the forest.
In here there is bushy undergrowth, almost like a maze.
A fish must have at least ' + str(neededInt) + ' intelligence to pass.
#### If gold hasn't been found yet
Your team comes out into a grassy clearing and finds a small sack!
Oh my fish! It\'s 15 Fishian gold!
#### If Arco hasn't been met yet
Your team comes out into a grassy clearing.
There is a small, intricate sea glass knife hidden by the brush.
You look closely...and see that a fish has snuck up behind you!
The fish is light gray with dark gray fins and brilliant ice blue eyes.
##### If Pizzicato isn't in team
The fish asks, \'Are you with Dab?\'
You reply, \'No\'.'
'Then he replies: \'Beat me in a duel...and I will join you.\'
###### If Arco wins
The fish has defeated all. Sadly you retreat back to the safety of your camp.
\'If you can\'t even defeat me, don\'t even think of taking on Dab!\'
\'Wait, who are you? You\'re somehow familiar.\' ' + Team[len(Team)-1] + ' says.
\'I am Arco. Arco of Kelp Ridge.\'
###### If Arco loses
(Team member) has defeated the fish!
\'Wait, who are you? You\'re somehow familiar.\' ' + Team[len(Team)-1] + ' says.
\'I am Arco. Arco of Kelp Ridge.\'
(Arco joins team)
##### If Pizzicato is in team
The fish\'s eyes widen when he sees Pizzicato.
\'Arco!\' Pizzicato shouts. 
The fish (presumably Arco) drops his knife. \'...Pizzicato?\'
\'Yes! Arco, it\'s me!\'
Arco turns to you. \'I think I will join you... for Pizzicato.\'
(Arco joins team)
#### If else
Your team comes out in a grassy clearing.
There is nothing here.
### If plains:
#### If hasn't met Pizzicato yet
print('You and your team head toward the plain.')
    print('There is a green bush.')
    print('Oh no! You see a fish skulking by.')
    print('You can attack or hide.')
    desicion = input('But which one?(a/h) ')
    if desicion == 'a':
        if 'Arco the Fish' in Team:
            print('The fish\'s eyes widen. \'Arco?\'')
            print('\'Pizzicato!\' Arco says.')
            print('\'I  will join you... for Arco.\' the fish(presumably Pizzicato) says.')
            pizzicato = personAttributes('Pizzicato', 'the Fish', 8, 18, 15, 17, 6, 'Female', 'jet black', 'light gray',
                                         'grass green', None, None)
            addFish(fishArray, pizzicato)
            fishianGold += 250
        else:
            losses = 0
            print('Attack! If a fish has over 12 strength and over 14 intelligence, they may win.')
            for i in Team:
                if (fishArray[i].strength > 12) and (fishArray[i].strength > 14):
                    print(i + ' has beaten the fish!')
                    break
                else:
                    print(i + ' was unable to defeat the fish.')
                    losses += 1
            if losses == len(Team):
                print('The fish has defeated all. She robs you of your Fishian gold and leaves.')
                fishianGold = 0
                print('\'I am Pizzicato! And I am your death.\'')
            else:
                print('The fish,  battered and wet with her own blood, leaves.')
                if fishArray[i].strength > 19:
                    print('\'What--I\'ve never met so strong a fish.\'')
                    print('\'Maybe I\'ll join you...\'')
                    pizzicato = personAttributes('Pizzicato', 'the Fish', 8, 18, 15, 17, 6, 'Female', 'jet black',
                                                 'light gray', 'grass green', None, None)
                    addFish(fishArray, pizzicato)
                    fishianGold += 250
                else:
                    print('\'Don\'t come back.\'')
        metPizz = True
    elif desicion == 'h':
        print('Sadly the one green bush is insufficient for hiding.')
        if 'Arco the Fish' in Team:
            print('The fish finds you...but then')
            print('the fish\'s eyes widen. \'Arco?\'')
            print('\'Pizzicato!\' Arco says.')
            print('\'I  will join you... for Arco.\' the fish(presumably Pizzicato) says.')
            pizzicato = personAttributes('Pizzicato', 'the Fish', 8, 18, 15, 17, 6, 'Female', 'jet black', 'light gray',
                                         'grass green', None, None)
            addFish(fishArray, pizzicato)
            fishianGold += 250
        else:
            print('The fish quickly finds you and robs you of your Fishian gold.')
            fishianGold = 0
            print('\'I am Pizzicato! And I am your death.\'')
        metPizz = True
    return fishianGold, metPizz
            fishianGold, metPizz = meetPizzicato(Team, fishianGold, metPizz)
        elif metIodine == False:
            metIodine, items = meetIodine(Team, items, metIodine)
        else:
            print('You and your team head toward the plain.')
            print('There is a green bush, but nothing else.')