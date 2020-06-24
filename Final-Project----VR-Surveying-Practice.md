## Final Project -- VR Surveying Practice

### Document:
> 啟動遊戲時，會先進入`BeginScene`，顯示遊玩方法以及`Start`按鈕，按下按鈕，會進入`GameScene`<br>
> 主遊戲視角為使用者第一人稱視角，可利用'w', 's', 'a' 和 'd' 鍵 '向前', '向後', '向左' 和 '向右'移動，按住滑鼠左鍵旋轉視野<br>
> 按下 'T' 可拿取全測站，'P' 可放置全測站至使用者的位置<br>
> 按下 'c' 可進入全測站鏡筒視角，再按一次即可恢復視角至第一人稱<br>
> 利用方向鍵操控全測站轉角<br> 
> 利用'n', 'm' 鍵切換需要稜鏡和免稜鏡的模式。<br>
> 按下 'LeftAlt' 可歸零水平轉角，按下 'Space' 可進行測量, 畫面中會呈現轉角與測得之距離<br>

### Scene 1: BeginScene
### Game Picture:
 <img src="https://i.imgur.com/WGgAn6V.png" width = "250" height = "350" alt="Begin Scene" align=center />

### Objects:
#### Scene 1 Object Hierarchy
* Directional Light : 場景的光線
* MainCamera : 呈現畫面的相機
* Canvas : 存放各式介面物件與按鈕 
* GameManager : 讓Canvas中的Start button 可以啟動功能，藉此切換場景，掛載`GameManager1.cs`
### Script:
#### `GameManager1.cs`:[Code](https://github.com/oldman3483/10802ICG/blob/master/VR_survey_proj/Assets/GameManager1.cs)
**Function :**
> * `OnStartGame()`: 切換至另外一個Scene

### Scene 2: GameScene
### Game Picture:
 <img src="https://i.imgur.com/ktgtu1w.png" width = "480" height = "300" alt="GameScene1" align=center />
 <img src="https://i.imgur.com/ivRxSSZ.png" width = "480" height = "300" alt="GameScene2" align=center /> <br>
 <img src="https://i.imgur.com/Gwc7xS7.png" width = "480" height = "300" alt="Target1" align=center />
 <img src="https://i.imgur.com/PywNemb.png" width = "480" height = "300" alt="Target2" align=center /> <br> 
 <img src="https://i.imgur.com/1bWmPDo.png" width = "480" height = "300" alt="Target2" align=center /> 
 <img src="https://i.imgur.com/ZocfSlR.png" width = "480" height = "300" alt="Target2" align=center /> <br>

### Objects:
#### Scene 2 Object Hierarchy
* Directional Light : 場景的光線
* map : 以下區塊為各項地圖上放置的物件<br>
> * desert4_building1: 作為練習測量的物件<br>
> * desert4_building2: 作為練習測量的物件<br>
> * Mirror1 : 作為測量所需的稜鏡之一<br>
> * Mirror2 : 作為測量所需的稜鏡之一<br><tb> 
> * Ground : 環境的地面<br>
> * instrument : 包含三角架與全測站物件<br>
> > * Tripod : 三角架模型 <br>
> > * Leica : 全測站模型，掛載 `totalStation.cs`<br>
* player : 作為玩家的物件， 掛載 `FreeCameraEntity.cs`和`PlayerBehave`
* Quit : 掛載`QuitGame.cs`
* cam_center : 作為切換視角之用，掛載`CameraCenter.cs `
* Canvas : 放置各種UI介面的呈現物件

### Script:
#### `FreeCameraEntity.cs`:[Code](https://github.com/oldman3483/10802ICG/blob/master/VR_survey_proj/Assets/FreeCameraEntity.cs)
> 使用於Player Object作為使用者視角，進行走動與操作儀器。<br>

**Function :**
>* `Start()`: 初始化滑鼠的位置，用於之後能利用滑鼠旋轉視野方向 <br>
>* `Update()`: 使用 'w', 's', 'a' 和 'd' 鍵 '向前', '向後', '向左' 和 '向右' 移動視角。按住滑鼠左鍵即可移動視野，視野將會隨著滑鼠位置移動。 <br>

#### `CameraCenter.cs`:[Code](https://github.com/oldman3483/10802ICG/blob/master/VR_survey_proj/Assets/CameraCenter.cs)
>本專案中設置兩個鏡頭，此Script作為鏡頭的中控台可利用按鍵 'c' 進行鏡頭切換。<br>

**Function :**
>* `Start()`:選擇特定index的相機作為呈現畫面
>* `Update()`:假如有按 'c' 的話將會選擇下一個index的相機最為呈現畫面
>* `SelectCamera()`: 啟用特定index的相機
>* `NextCamera()`: 相機index+1, 但不會大於向技術目


#### `TeleCam.cs`:[Code](https://github.com/oldman3483/10802ICG/blob/master/VR_survey_proj/Assets/TeleCam.cs)
>當垂直轉角>90會有鏡頭反轉的問題，此程式將會將鏡頭旋轉回來

**Function :**
>* `Update()` : 偵測目前的垂直轉角，超過一定角度，將會旋轉鏡頭

#### `totalStation.cs`:[Code](https://github.com/oldman3483/10802ICG/blob/master/VR_survey_proj/Assets/totalStation.cs)
>作為全測站的操作程式，利用方向鍵對全測站進行水平與垂直旋轉。<br>
可將全測站起始角度設置為0，且可計算操作全測站時的水平轉角以及與測得物體的距離。<br>
設有免稜鏡與稜鏡的模式，利用'n', 'm' 鍵切換。<br>

**Function :**
>* `Update()`:藉由使用方向鍵對全測站進行水平與垂直旋轉和'n', 'm' 鍵切換模式與 'leftAlt' 歸0轉角以及 'space' 鍵發射雷射光偵測物體
>* `DetectObject()`:發射雷射光回傳打到的第一個物件，藉此可知道是否有偵測到物體，並得到該物體的資訊
>* `RecoverDetectObject()`:恢復原本偵測物體的顏色與釋放原本被偵測物體的物件
>* `CalculateDistance()`:計算發射雷射光所打到的物體的距離
>* `IsMirror()`:判斷照準發射雷射光的物體是否為稜鏡，以搭配全測站不同模式下的功能
>* `CalculateAngle()`: 計算水平旋轉至當下位置時的角度
>* `SetAngleZero()`: 將水平轉角的初始值歸0


#### `PlayerBehave.cs`:[Code](https://github.com/oldman3483/10802ICG/blob/master/VR_survey_proj/Assets/PlayerBehave.cs)
>掛載在Player Object上，模擬拿取和放下全測站的功能 <br>

**Function :**
>* `Update()`: 藉由按下 'T' 可以拿起儀器，按下 'P' 放置儀器在Player所在的位置<br>

#### `ShowResultText.cs`:[Code](https://github.com/oldman3483/10802ICG/blob/master/VR_survey_proj/Assets/ShowResultText.cs)
>呈現計算後的數值於設定好的UI介面上 <br>

**Function :**
>* `Update()`: 當按下'Space'的同時，才會在特定的視野顯示欲呈現的文字<br>

#### `QuitGame.cs`:[Code](https://github.com/oldman3483/10802ICG/blob/master/VR_survey_proj/Assets/QuitGame.cs)
>按下 'esc' 鍵，會產生結束遊戲的視窗，含 'Cancel' 和 'Quit' 兩個按鈕。<br>

**Function :**
>* `GUIAlphaColor_0_to_1()`: 讓視窗出現時是漸變的出現，利用調整alpha值的方法
>* `Awake()`: 在螢幕中間產生方形的視窗介面
>* `OnGUI()`: 顯示視窗
>* `QuitWindow(int windowID)`: 在視窗內寫入文字與加上兩個按鈕，分別是 'Quit' 和 'Cancel'
>* `Update()`: 按下 'escape' 鍵就會產生視窗

### Extra:
利用sprite 與 sprite mask 的相互搭配產生模擬鏡筒與具有十字絲可瞄準的畫面(如下圖)
