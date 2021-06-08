# Ghost Racer

## Redux

### States


### State components
- loggedIn
- 

## API

### private
#### (header要附帶一個變數token:為使用者帳號，沒附帶就回傳401，驗證錯誤就回傳403)
getProfile/ID 取得某人資料 GET
res: ID:自己ID:string,speed:打字速度:int,(待新增)

updateHistory 上傳過去資料 POST
req: speed:速度:int,hash:文本hash:string,Opponent1:對手1:str,Opponent2:對手2:str,Opponent3:對手3:str
res: success:是否成功:bool,throw:錯誤原因:string
(如果success是true然後throw非空，代表進行故事模式)


randomAticle 隨機取得文章 GET
res: text:文章文本:string, hash:文本hash:string

randomOpponent 取得競賽對手 POST
req: ID:自己的ID:string, Ladder:是否天梯:int, hash:比賽文本hash:string
res: Opponent1:對手1:str,Opponent2:對手2:str,Opponent0:對手0:str
Speed1:對手1速度:int,Speed2:對手2速度:int,Speed0:對手0速度:int,
(Ladder=true,Opponent只會有一個)
addFriend 新增好友 POST
req: ID:好友ID:string
res: success:是否成功:bool,throw:錯誤原因:string
(錯誤可能原因:"Your friend doesn't exist")

getFriendList 取得好友列表 GET
res: friend0:好友0:string,friend1:好友1:string,friend2:好友2:string,...len:好友數量:int

getLadder 取得天梯選手資訊 GET
res: people0:people0的名字:string,score0:people0的score:int,people1:people1的名字:string,score1:people1的score:int,people2:people2的名字:string,score2:people2的score:int,...len:天梯選手數量:int

updateLadder 上傳天梯資料 POST
req: speed:玩家速度:int, hash:文本hash:string, money:下注:int
res: success:是否成功:bool,throw:錯誤原因:string,result:上升或下降名次:int
(result:2147483647代表原本並未排名)

rankLadder 取得玩家天梯排名 GET
req: result:排名:int
(result:-1代表原本並未排名)
文本加密使用[sha256](https://www.npmjs.com/package/js-sha256)

## Packages
### Common
|package|version|
|-|-|
|webpack|4.43|
|webpack-cli|3.3.11|
|webpack-dev-server|3.11|
|babel|8.1|
|uuid|8.3|
|moment|2.29.1|



### Frontend
| package | version |
| -------- | -------- |
| boostrap| 5.0.2|
| p5 | 1.3.1|
| phaser | 3.15.1|
| redux | 4.1|
| react 全家桶 * | 17.0.2|
| axios | 0.21.1|
|

### Backend
| package | version |
| -------- | -------- |
|express|4.17|
|pg-promise|10.10.2|
