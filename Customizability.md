**Customizability of development cards**
============

In our game, development cards have a limited customizability range based on the card Type:
  * **Territory cards**:
       * As all cards you can change id, name and period to the card.
       * They don't require any cost, so we don't take the cost into consideration for this type of card
         and so we don't allow a territory card with a cost.
       * Their effects (both immediate and harvest) can only consist of a resource chest where the amount of each resource  
         in the chest can be arbitrarily changed.
       * Each territory card has a Harvest Cost that can be changed as well
  * **Building cards**:
       * As all cards you can change id, name and period to the card.
       * A building card cost can be a certain amount of **coins**, **woods**, **stones** and **servants**.
       * Its immediate effect can be to instantly get **faith points** and/or **victory points**.
       * Arbitrary production activation cost.
       * Its permanent effect can be one of three main kinds:
            1. Get some **privilege councils**, **coins**, **military points** and **victory points**.
            2. Receive _n_ **coins** or **military points** for every card of a specific type _t_ in possession.
            3. Pay _n1_ of resource _r1_ and (optional) _n2_ of resource _r2_ and (optional) _n3_ of resource _r3_ to get 
               _n4_ of resource _r4_ and (optional) _n2_ of resource _r4_ (r3 and r4 can be **privilege councils**).

  * **Character cards**:
       * As all cards you can change id, name and period to the card.
       * They only cost **coins**, so we don't consider character cards with a different cost.
       * Their effects are various and we gave them the following customizability:
            * Get an amount of **military  points** or **faith points** or **council privileges**
            * Sum n to player's harvest / production values.
            * Sum n to player's action value when taking a card of a specific type t.
            * Take with a n action value a card of type t
            * Get a discount (and an alternative discount) of n on a certain resource of type t (and optionally on another 
              resource of type t)
            * Prevent from taking the action space bonus related to the third and the fourth floor of a tower
            * Take n **victory points**, foreach m **military points**
            * Take n **victory points**, foreach card of type t
            * Activate a Harvest or Production action with a value of n
  * **Venture cards**:
       * As all cards you can change id, name and period to the card.
       * A Venture card cost can be a certain amount of **coins**, **woods**, **stones** and **servants** and 
         **militaryPoints** if you have a specific **militaryPoints** required amount, also variable in the file.
       * Venture cards can have two alternatives cost, one of these "prices" is always based on **militaryPoint** and the 
         player should have the faculty to choose which cost he wants to pay. 
       * Its immediate effect can be to instantly get a various amount and type of all the in game resources: 
         **coin**,**wood**,**stone**,**servant**,**faithPoint**,**victoryPoint**,**militaryPoint**,**councilPrivilege**.
       * The immediate effect could also be to activate an instant production or harvest action with a certain value. 
       * Its permanent effect can be only to receive a variable amount of **victoryPoints**
 

# Board customizability
       We covered all the requirements about the customizability of the board, so we use file (.txt format) data to store 
       and fetch all the data about Development Cards, Excomunication Cards, Action Space Bonuses, and all the other board 
       (except for the market) element and moreover we take from file the timeout called for accessing a new 
       game or for finishing your turn.


