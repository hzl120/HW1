在傳統的 Q-Learning 中，我們使用一個巨大的表格（Q-Table）來記錄每一個狀態（State）採取某個動作（Action）後預期能獲得的分數（Q-Value）。

DQN 的解法： 把這個「表格」換成一個 「神經網路」 (Neural Network)。
我們不再查表，而是把畫面（狀態）輸入給神經網路，讓它預測每個動作的 Q-Value。這就像是用一個大腦來判斷現在該做什麼，而不是去翻一本無限厚的字典。

2. DQN 的核心運作流程DQN 的目標是訓練一個神經網路來逼近最佳的 Q 函數。輸入 (State)： 通常是遊戲畫面的像素 (Pixels) 或者感測器的數值。處理 (Neural Network)： 透過卷積神經網路 (CNN) 或全連接層 (MLP) 處理資訊。輸出 (Q-Values)： 網路輸出每個可能動作（如：上、下、左、右）的分數。決策 (Action)： Agent 選擇分數最高的動作（或者偶爾隨機探索）。學習 (Update)： 根據動作後的獎勵 (Reward) 和下一個狀態，利用 貝爾曼方程式 (Bellman Equation) 來更新網路的權重。

<img width="372" height="81" alt="Image" src="https://github.com/user-attachments/assets/85ba884d-b5bc-4af0-b689-e9cc5f95c0c8" />

<img width="823" height="502" alt="Image" src="https://github.com/user-attachments/assets/614044d3-c455-4705-b412-338f25514a0c" />





3. DQN 的兩大關鍵技術 (Secret Sauce)
單純把 Q-Learning 套用在神經網路上通常會失敗（訓練不穩定），DQN 引入了兩個關鍵機制來解決這個問題：
A. 經驗回放 (Experience Replay)
問題： 遊戲中的數據是連續的（這一秒的畫面跟下一秒很像），這種高度相關性會讓神經網路「學偏了」或導致訓練發散。
解法： 建立一個 Replay Buffer (記憶庫)。Agent 玩遊戲時，把經歷過的 (狀態, 動作, 獎勵, 下一個狀態) 存進去。訓練時，隨機抽取一小批過往的經驗來訓練。
好處： 打破了時間的相關性，讓訓練數據分佈更均勻，訓練更穩定。


B. 目標網路 (Target Network)
問題： 在訓練時，我們用網路預測的值來更新同一個網路。這就像是「一邊追著自己的尾巴一邊跑」，目標一直在變，導致訓練很難收斂。
解法： 建立兩個結構一樣的網路：
Main Network (評估網路)： 負責即時行動，參數隨時更新。
Target Network (目標網路)： 負責計算訓練目標，參數固定一段時間才更新一次（從 Main Network 複製過來）。
好處： 讓學習的目標暫時固定住，就像射箭時靶心不動，學習效率會高很多。

<img width="847" height="475" alt="Image" src="https://github.com/user-attachments/assets/eea0bc22-6f20-4659-858f-f0b2f8ed2250" />

<img width="877" height="537" alt="Image" src="https://github.com/user-attachments/assets/3cde6a0e-dec7-4bb8-b2ec-155700273699" />
