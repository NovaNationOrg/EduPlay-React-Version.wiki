# Student App

## Steps:
### 1) Initial Game Creation

* Add to the game-listing.tsx file's enum, "GameMapping" with its game code in the following format:
> 'Game Code followed by Game Name'
> `"_<game_code>_" = "<game_name>"`.


***
### 2) Table Creation

Navigate as follows:

> src > database > interfaces

In this folder, create a folder with interfaces that would represent the table's schema

><u> Example interface

```
export interface GameNameGame { // This would be an example trivia game
    id: number;
    question: string;
    answer: string;
    game_id: string;
    category: string;
    points: number;
    category_num: number;
}

```



*** 

### 3) Add to Game Loading functionality

> <u> **Firstly**
* Add to the game-selector.tsx file's gameSelector function, updating the switch case as follows:


> Before
```
   switch(splitData[0]){
        case "_jp_":
            loadJeopardy(splitData,gameFound)
            break
        case "_hm_":
            loadHangman(splitData,gameFound)
            break        
    }
```

>After
```
   switch(splitData[0]){
        case "_jp_":
            loadJeopardy(splitData,gameFound)
            break
        case "_hm_":
            loadHangman(splitData,gameFound)
            break     
        case "_<game_code>_":
            loadGameName(splitData,gameFound)
            break   
    }
```

> <u> **Secondly**

**Create the loadGameName function**

Create a <game_name>-loader.ts file under the components folder, following this general format (It would be best to create a loader functions folder and put them all there)

```
export default function loadGameName(gameData: string[],gameFound:boolean){
    if (gameData?.length < 4) { // This line is responsible for testing if it's an invalid game payload. For example at least one hangman category and question should be present in this payload(2 lines for the header and 2 lines for the game data)
        return false
    }
    const game_id = gameData[1]
        if(!gameFound){
            initializeStorage(game_id)
            addGameNameGame(gameData)
        }
        else{
            if(localStorage.getItem("curr_game") !=game_id){
                initializeStorage(game_id)
            }
        }
        
    
        return true
}

```

> <u> **Lastly**





### 2) Payload Setup
* Add the game to the payload-manager.tsx file based on the following criteria:
> Add the <game_code> the switch case with the payload being assigned to the result of your new payload handler function.

> To create the payload handler for the game, the following are required:

    - game_code - This refers to the new game code being added, Eg. "_jp_"

    - qrPayload - This refers to the data being transferred via QR Codes.

    - qrBuffer - This refers to the maximum length of characters per QR Code.


### 3) CSV File Import
* Add a new game tag via the gameOptions const in the csv-import-funct.tsx
> The format should be as follows: ` {id: "_jp_", name: "Jeopardy"}
> Add to the switch case in the processFile
Further, the game code is added to the switch in the reader.onload in the same file to process the given game file.

### 4) Final Setup
A new interface must be added to the database folder

Components for the new game are to be added in a separate folder within the components folder.

The relevant game would also be added to the games folder where it will return the game design as a JSX Element.

# Note:
## Under NO circumstances use localStorage.clear()