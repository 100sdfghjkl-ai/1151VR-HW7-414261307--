https://www.youtube.com/watch?v=7mqhg52c8ZQ
<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/1e16f219-ff0e-47a3-9d83-a0eb20d1ccfa" />
在掉落物的製作上，先於下方 Project 視窗建立三個 Material 材質球並分別調成黃色、淺灰色與橘棕色，接著在場景中建立三個 Cylinder 圓柱體，將旋轉角度設為 (90, 0, 0)、縮放比例設為 (1, 0.15, 1) 使其呈現扁平硬幣外觀，並套用對應顏色。
在硬幣的 Capsule Collider 元件中必須勾選 Is Trigger 設為觸發器，讓角色接住時能直接吸收而不會產生物理彈開，同時掛載 CoinController 腳本，將金幣、銀幣與銅幣的分數分別設為 1000、100 與 10 元，設定硬幣從上方往下掉落並於掉出畫面下緣時自動 Destroy 銷毀。完成設定後，將這三個硬幣物件從 Hierarchy 拖曳至 Project 視窗轉存為藍色的 Prefab 預製物，再將場景中的原始物件刪除即可。   
接著建立遊戲介面，在 Hierarchy 透過 UI 選單新增兩個 Text 文字物件，分別命名為 MoneyText 與 TimerText 用於顯示所持金錢數與倒數時間。在 Inspector 的 Rect Transform 錨點設定中，按住 Alt 與 Shift 鍵分別將兩者固定在畫面的左上角與右上角，並把字體大小調整為 30，初始文字分別設定為 Money: 0 與 Timer: 60s。   
完成場景物件後，建立兩個空物件分別命名為 GameDirector 與 CoinFactory。在 GameDirector 上掛載 Director 腳本，並將場景中的 MoneyText 與 TimerText 拖曳進對應欄位，負責接收角色通知以更新分數、同步刷新倒數計時並在時間歸零時停止遊戲；同時在 Player 物件掛載 PlayerController 腳本，把 GameDirector 拖入其 Director 欄位以建立加分通知連線。最後在 CoinFactory 上掛載 Factory 腳本，將 Project 視窗中的金幣、銀幣與銅幣三個 Prefab 放入對應欄位，並依照需求調整生成間隔時間（Interval）、掉落速度（Speed）與三者的出現機率權重（Rate），使產生器能定時在畫面上方由左至右隨機生成硬幣。
