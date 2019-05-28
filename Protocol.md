根據 master [666691a](https://github.com/Straight-A-students/Instant-Insanity/tree/666691acbd67584de48b6e50de2b37dbbd596533) (5/25 9:02)


# [material](https://github.com/Straight-A-students/Instant-Insanity/blob/master/material.js)
## Const
### BRICKFACEKEYS
### BACKGROUNDFACEKEYS
### WALLKEYS
### loadEnd()
8 lines
## Class
### MaterialManager
#### constructor(arr)
14 lines
#### get(label)
4 lines
#### getList(type)
7 lines
#### brickStyles()
3 lines
#### backgrounds()
3 lines
#### addBackground()
13 lines
#### addBrickStyle()
14 lines


# [achievement](https://github.com/Straight-A-students/Instant-Insanity/blob/master/achievement.js)
## Class
### AchievementEntry
#### constructor(type, description, gifts, unlocked, hasGift)
6 lines
  + Number    type\
    0\. 一般\
    1\. 特殊\
    2\. 隱藏
  + String    description
  + Number    gifts\
    0\. 兌換券\
    n\. 第n方塊
  + Boolean   unlocked
  + Boolean   hasGift

# [displayer](https://github.com/Straight-A-students/Instant-Insanity/blob/master/displayer.js)
## Class
### Displayer
#### constructor(appElem)
63 lines
  + Object    renderer
  + Object    scene
  + Object    camera
  + Object    pointLight
  + Object    cameraInfo
  + Object    mouseInfo
  + Number    displayType
  + Object    rayCaster
  + Array     gameBricks[Brick]
  + Array     selectorBricks[Brick]
  + Object    gameGroup
  + Object    selectorGroup
  + Object    mouseVector
  + Number    appWidth
  + Number    appHeight
  + Object    appElem
  + Function  display(displayType)
#### display(displayType)
6 lines
  + 0\. just Background\
  + 1\. gaming bricks\
  + 2\. select bricks
#### resize(width, height)
17 lines
#### calcCamera()
11 lines
#### setGameBricks(bricks)
13 lines
  + Array   bricks[Brick]
#### setBrickSelectors(bricks)
23 lines
  + Array   bricks[Brick]

<!-- mouse events -->
#### mouseDownEvent(e)
22 lines
#### mouseMoveEvent(e)
22 lines
#### mouseUpEvent(e)
15 lines
#### wheelEvent(e)
9 lines
#### calcMouseRay(e)
39 lines

### Displayer4BrickStyle
#### constructor (appElem)
16 lines
#### applyContainer(appElem)
5 lines
#### mouseDownEvent(e)
6 lines
#### wheelEvent(e)
8 lines
#### calcCamera()
11 lines


# [achievement](https://github.com/Straight-A-students/Instant-Insanity/blob/master/achievement.js)
## Const
### POSSIBLEQUATERNION
19 lines
## Class
### Brick
#### constructor(app, facePattern)
19 lines
  + App       app
  + String    materialName
  + Array     facePattern
    + get top,bottom,left,right,front,back [faceId: 0-5]
  + Array     facePatternOriginal
    + get top,bottom,left,right,front,back [faceId: 0-5]
  + Object    orientation
    + get x,y,z [0,1,2,3]
  + Object    rotation
    + get set x
    + get set y
    + get set z
#### rotateX(angle)
22 lines
#### rotateY(angle)
22 lines
#### rotateZ(angle)
22 lines

<!-- mouse events  -->
#### mouseDownEvent(x, y, faceX, faceY, faceZ)
17 lines
#### mouseMoveEvent(x, y)
35 lines
#### mouseUpEvent()
73 lines

### GameBrick
#### constructor(app, facePattern)
3 lines
  + ...Brick
#### rotateX(angle)
5 lines
#### rotateY(angle)
5 lines
#### rotateZ(angle)
5 lines

### SelectorBrick
#### constructor(app, facePattern)
5 lines
  + ...Brick
#### mouseUpEvent()
5 lines


# [game](https://github.com/Straight-A-students/Instant-Insanity/blob/master/game.js)
## Class
### Game
#### constructor(app)
100 lines
  + App          app
  + GameBrick[]  bricks[]
  + Number       timeCounter
  + Number       stepCounter
#### start() - Added in 1032c93
4 lines
#### pause() - Added in 1032c93
4 lines
#### getTime() - Added in 1032c93
7 lines
#### timePadding() - Added in 1032c93
6 lines
#### getTimeFormatted() - Added in 1032c93
17 lines
#### getStep() - Added in 1032c93
3 lines
#### getStepFormatted() - Added in 1032c93
3 lines
#### isResolve() - Added in da44d08
17 lines


# [game](https://github.com/Straight-A-students/Instant-Insanity/blob/master/game.js)
## Class
### App
#### constructor()
130 lines
  + Displayer displayer
  + Number    brickCount
  + String    materialName
  + Game      game
  + Number    volume
  + Audio     bgm

#### changeBackground(label)
5 lines
#### displayBrickStyle(appElem)
10 lines

<!-- 主頁 -->
#### clearPage()
6 lines
#### gotoHome()
32 lines
#### start()
166 lines
#### gotoSetting()
50 lines
#### gotoAchievement()
56 lines

<!-- 遊戲畫面 -->
#### pause()
4 lines
#### submit()
9 lines

<!-- 遊戲畫面_暫停中 -->
#### continue()
4 lines
#### restart()
3 lines
#### exit()
3 lines
#### setVolume(value)
3 lines

<!-- setting page -->
#### increaseBrickCount()
8 lines
#### decreaseBrickCount()
8 lines
#### setBrickTexture(textureId)
3 lines

<!-- achievement page -->
#### pickupGift(achievementId)
3 lines


# Html
### 主畫面
  + <button onclick="app.start()">開始按鈕</button>
  + etc...
