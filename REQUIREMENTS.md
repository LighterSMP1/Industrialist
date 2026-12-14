# Requirements in the owner's own words

Copied exactly, typos included. Never edit this text. Add new requirements at the bottom.

## 1. The idea

```
I always wonder of a problem
Which is
What would be the most compact possible farms.
Mean like CPP. What would be the most compact possible CPP. The path by which we would be going to follow how CPP Works. Thats the easy part. The hard part is. Placing them as much as compact way with proper piping.
So I thought one thing.
I thought to build a 2D Simulation and say AI to write a Algorithm that searches through throusends of possible design and gives the most compact one.
```

## 2. The app

```
I will build a APP.
In that APP, you will see thease things.
1) Landing Page
2) Login/Registration Page
3) Dashboard
4) Your Research Tree
5) Factory Layout Designer
6) Community Factory Layouts
7) Your Profile


Now let me describe everything.
1) Landing Page: It will show Info of our website. What it can do. Profesonnal senior dev UI/UX for attraction. Fast, smooth, eye calming, physicologycally atrractivness.

2) Login/Registration Page: Good UI/UX. No trace for AI Generated. Clean, Minimal, Eye Calming, Physicologycally Attractive.

3) Dashboard: From this page, you can open your previously saved factory layout and improve it.

4) Your Research Tree: It is the research tree. It will say the Factory Layout Designer that which machines you have unlocked.

5) Factory Layout Designer: It can design your factory layout to produce Item, produce liquid, produce electricity, scrub pollution with 3 modes.

6) Community Factory Layouts: It will show the most popular, most compact (by doing Production/land) , most cheap (by doing Production/price) Factory Layouts of any Item/Liquid.

7) Your Profile: It will show your Rank. Your balance to create any factory layout. Your email, username, change password, logout options.
```

## 3. Project files

```
Ok. I will make it in github.
Create files. So you wont forget anything.
```

## 4. Research Tree

```
Now lets say you about more.

1) Research Tree:
When you will open that page. You will see 2 options, start a new Research Tree or open any previous Research Tree to edit.
To create any Research Tree, you will need to name it, select a game version.
When you open a Research Tree. It will be devided into 3 parts. 1) Production, 2) Energy, 3) Utility. You have thease things you can do. 1) Can reset Research Tree (Need Confirmation), makes the research tree at zero. 2) Can mark any research as done 3) Can mark any research undone. (Need Confirmation)
You will also have a limited amounts of slots to create research tress to stop abuse.

Add thease things in the files and then i will say you about Factory Layout Designer.
```

## 5. Factory Layout Designer

```
Now lets say about Factory Layout Designer.
When you go to that page.
You can create a Layout according to you with customization as your own.

At first it will show 3 modes. 1) Place, 2) Budget, 3) Balanced
- Selecting place, it will try to find the most compact possible farm. Place will have 10 minutes to 24 hour time. This time says, for how much time algorithm will hunt to find layout and improve.
- Selecting budget, it will try to find the most cheapest possible farm. Budget will have 5 minutes to 1h hour time. This time says, for how much time algorithm will hunt to find layout and improve.
- Selecting Balanced, it will try to find the most Balanced possible farm. Balance will have 2 minutes to 15 minutes time. This time says, for how much time algorithm will hunt to find layout and improve.

Then it will say to select a saved research tree.

Then it will show 4 things.
- Item Production Factory
- Liquid Production Factory
- Power Production Factory
- Pollution Cleaner Factory [Only shows when your research tree have scrubbers unlocked]


1) If selected Item Production, it will show all possible items you can produce according to your Research Tree and version.
After selecting a Item, you can select optional thing like, (i) Own Power, (ii) Own Pollution Cleaner [If scrubbers are unlocked in Research Tree]
- Own power creates power for the factory according to its power consumption. It uses Research tree to see which power production ways are unlocked, uses the one which can fit the mode.
- Own Pollution Cleaner works same.

After the optionals. They will be needed to select how much Item/s output they want from the factory. The algorithm always try to get the =< output.

2) If selected Liquid Production, it will show all possible Liquids (The ones which can go through Liquid Pipe) you can produce according to your Research Tree and version.
After selecting a Liquid, you can select optional thing like, (i) Own Power, (ii) Own Pollution Cleaner [If scrubbers are unlocked in Research Tree]
- Own power creates power for the factory according to its power consumption. It uses Research tree to see which power production ways are unlocked, uses the one which can fit the mode.
- Own Pollution Cleaner works same.

After the optionals. They will be needed to select how much Liquid/s output they want from the factory. The algorithm always try to get the =< output.

3) If selected Power Production, it will show all possible Power Production options in front of him according to his Research Tree and version like: Moduler Diesel Generator, Diesel Generator, Large Diesel Generator etc others.
After he select that. He can select an optional thing. (i) Own Pollution Cleaner
It will always use the best way to build pollution cleaner according to his mode + Research Tree +
Then he needs to set the power output/s he needs.  The algorithm always try to get the =< output after covering its own Power Creating Machines + Optional Pollution Cleaners.

4) If selected Pollution Cleaner factory. It will say how much pollution/s it needs to clear + optional own power farm. It will try to find the best power farm according to power consumption (Pollution Cleaner + Own) + Research Tree + Mode.
The algorithm will always try to  find the =< Pollution Cleaner/s after covering the extra pollution from own Power Farm (Optional)

And at last it will have another option. Instant Fire vs Slow Fire. Users can select any one.
The difference. Instant fire uses Overflow Gate and Slow Fire uses T Junctions.
If you line up 10 Machines and connect each machine with a T junction. Then the first machine gets 50%, 2nd machine gets 25%, 3rd machine gets 12.5% until the last one, until the first one blotes up and the 2nd one gets more input. Thats how slow fire works. Reward: Simple Setup, Compact Space. Disadvantage: Slow startups to get reach the peak farm's Item/Liquid/Power/Pollution Cleaner per second.
The instant startup fixes it by using Overflow Gate, we can se how much % item will overflow and how much will go straight. Like if 10 machines lined up. First Overflow Gate sets 10%, 2nd Overflow Gate sets 11.11111%, 3rd Overflow Gate sets 12.5%, 4th Overflow Gate sets, 14.2857...% until the 8th one. When 9th one comes, it uses normal T, because it seperates 50% and gives 50% to 9th one and rest of the one to 10th.

After all of thease the user will give it a name and start the Laout Designe Hunt.
The Layout Designer Must be very very very very very very very very very advanced. It should improve itself simultaneously and find the best one. It should knows how to use normal pipes. Pipe section, junktions, Overflow Gate, Pipe Valve, Cold Bypass Pipe, Large Liquid Pipes,  Large Liquid Item Passthrough & Liquid Passthrough, Conversion adapter, Large Intersection properly. It should know proper placement. The farm will not only show Placement, it will also show Piping, Wiring through nodes to nodes. If own power is not selected, it will place poles and gives connect it to machines and make a way out of factory area so players can connect that pole to external power to power machines, also make sure everything is well maintained, proper. It should know everything so it will not waste time.

Do deep research, understand every my word. No word I write for extra. Do research and update files with properly that none of my word got lost.
```
