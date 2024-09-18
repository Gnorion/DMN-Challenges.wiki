[Original Problem Specification](https://dmcommunity.org/challenge/make-a-good-burger/)

[Download DMN Model](https://github.com/Gnorion/DMN-Challenges/blob/main/DMC04%20Make%20a%20Good%20Burger.dmn)

![image](https://github.com/user-attachments/assets/535e8549-9291-4d2f-82c3-54e6a66f3c04)

![image](https://github.com/user-attachments/assets/e2674278-8969-46af-8919-38506fd85710)

## Generate All Burgers
```
for patties in 0..pattyMax, buns in 0..bunMax , cheese in 0..cheeseMax, onions in 0..onionsMax, ketchup_lettuce in 0..ketchup_lettuceMax, pickles_tomato in 0..pickles_tomatoMax // variable counts
return
  {
  quantities:     string(patties) + " " + string(buns) + " " +string(cheese) + " " +string(onions) + " " +string(ketchup_lettuce) + " " +string(pickles_tomato),
    
  total sodium:   patties              * ingredients[name="beef patty"].sodium[1] +
                  buns                 * ingredients[name="bun"       ].sodium[1] +
                  cheese               * ingredients[name="cheese"    ].sodium[1] +
                  onions               * ingredients[name="onions"    ].sodium[1] +
                  ketchup_lettuce      * ingredients[name="ketchup"   ].sodium[1] +
                  ketchup_lettuce      * ingredients[name="lettuce"   ].sodium[1] +
                  pickles_tomato       * ingredients[name="pickles"   ].sodium[1] +
                  pickles_tomato       * ingredients[name="tomato"    ].sodium[1],
    
  total fat:      patties              * ingredients[name="beef patty"].fat[1] +
                  buns                 * ingredients[name="bun"       ].fat[1] +
                  cheese               * ingredients[name="cheese"    ].fat[1] +
                  onions               * ingredients[name="onions"    ].fat[1] +
                  ketchup_lettuce      * ingredients[name="ketchup"   ].fat[1] +
                  ketchup_lettuce      * ingredients[name="lettuce"   ].fat[1] +
                  pickles_tomato       * ingredients[name="pickles"   ].fat[1] +
                  pickles_tomato       * ingredients[name="tomato"    ].fat[1],
    
  total calories: patties              * ingredients[name="beef patty"].calories[1] +
                  buns                 * ingredients[name="bun"       ].calories[1] +
                  cheese               * ingredients[name="cheese"    ].calories[1] +
                  onions               * ingredients[name="onions"    ].calories[1] +
                  ketchup_lettuce      * ingredients[name="ketchup"   ].calories[1] +
                  ketchup_lettuce      * ingredients[name="lettuce"   ].calories[1] +
                  pickles_tomato       * ingredients[name="pickles"   ].calories[1] +
                  pickles_tomato       * ingredients[name="tomato"    ].calories[1],
    
  total cost:     patties              * ingredients[name="beef patty"].cost[1] +
                  buns                 * ingredients[name="bun"       ].cost[1] +
                  cheese               * ingredients[name="cheese"    ].cost[1] +
                  onions               * ingredients[name="onions"    ].cost[1] +
                  ketchup_lettuce      * ingredients[name="ketchup"   ].cost[1] +
                  ketchup_lettuce      * ingredients[name="lettuce"   ].cost[1] +
                  pickles_tomato       * ingredients[name="pickles"   ].cost[1] +
                  pickles_tomato       * ingredients[name="tomato"    ].cost[1]   
  }
```
## Find Healthy Burgers
```
all burgers[ total sodium < 3000 and total fat < 150 and total calories < 3000]
```

## Count Healthy Burgers
```
count(healthy burgers)
```