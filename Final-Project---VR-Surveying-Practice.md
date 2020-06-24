## Final Project -- VR Surveying Practice

### Game Picture:

### Document:

### Scene 1: BeginScene

### Scene 2: GameScene

### Objects:
#### Object Hierarchy
* map


### Script:
#### FreeCamera:[Code]()
使用於Player Object作為使用者視角，進行走動與操作儀器。<br>
**Function :**
* Start(): 初始化滑鼠的位置，用於之後能利用滑鼠旋轉視野方向 <br>
* Update(): 使用 'w', 's', 'a' 和 'd'鍵'向前', '向後', '向左'和 '向右' 移動視角。按住滑鼠左鍵即可移動視野，視野將會隨著滑鼠位置移動。 <br>

#### CameraCenter:[Code]()
本專案中設置兩個鏡頭，此Script作為鏡頭的中控台可利用按鍵'c'進行鏡頭切換。<br>
**Function :**



#### GameManager1:[Code]()

**Function :**

#### TeleCam:[Code]()

**Function :**

#### totalStation:[Code]()

**Function :**

#### PlayerBehave:[Code]()
掛載在Player Object上，模擬拿取和放下全測站的功能。<br>
**Function :**

#### ShowResultText:[Code]()
呈現計算後的數值於設定好的UI介面上
**Function :**

#### QuitGame:[Code]()

**Function :**

