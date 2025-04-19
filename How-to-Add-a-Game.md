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

> Add the database table as follows

```
const db = new Dexie('EduPlayDB') as Dexie & {
    gameList: EntityTable<Game, 'gameNum'>;
    jeopardyData: EntityTable<JeopardyGame, 'id'>;
    hangmanData: EntityTable<HangmanGame, 'id'>;
    gameName: EntityTable<GameNameGame, 'id'>
    gameResults: EntityTable<GameResults,'id'>;
   
}

```

```
db.version(2).stores({
    gameName : "++id,normal_index,[compound index+coumpound index]"
})
```

**<u> ENSURE THAT YOU FOLLOW THE DEXIE DOCS WHEN ADDING NEW TABLES**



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
** Create the addGameNameGame function **

Create a file under game-loaders as follows

> Path: (database > scripts > game-loaders)

![image](https://github.com/user-attachments/assets/79f9af07-3ca7-4578-b56f-128013a94d76)

Ensure that this line is included within the function and then include your own custom logic to load it into the 


```
 const game_id = gameNameContent![1]
    await db.gameList.add({
        game_code: gameNameContent![0],
        date: new Date(),
        game_id: game_id
    })
```
***


# Notice:
## Under NO circumstances use localStorage.clear()
- Many components utilize localStorage for data persistence. Therefore, this will break many mechanisms.
- When upgrading the database tables, follow the given tutorials:
    > [Database Versioning](https://dexie.org/docs/Tutorial/Design#database-versioning)

    > [Database Upgrading](https://dexie.org/docs/Version/Version.upgrade())

    > [Dexie Version](https://dexie.org/docs/Dexie/Dexie.version())