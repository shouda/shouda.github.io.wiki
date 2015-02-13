# Vim

* [Vim cheatsheet](http://paulherron.com/blog/vim_cheatsheet/)
* [How to boost your Vim productivity](http://sheerun.net/2014/03/21/how-to-boost-your-vim-productivity/)

### Normal Mode
```text
u      - 還原上一次變動
U      - 還原所在行所有的變動
C-r    - redo

D      - 刪除游標所在的字元到行尾
Y      - 複製游標所在的字元到行尾

F9     - 切換貼上剪貼簿內容時是否自動格式化
gv     - 快速選擇上一次所貼上的內容

'.     - 跳到上一次編輯的行
''     - 跳到上一次游標所在的行

%      - 在對應的配對括弧或 tag 間來回跳躍

zz     - 將游標所在行放至螢幕中間
zt     - 將游標所在行放至螢幕頂端
zb     - 將游標所在行放至螢幕下端

L-UP   - 上一頁
L-DOWN - 下一頁
L-w    - 儲存檔案
L-h    - 切換搜尋關鍵字高亮
L-lw   - 切換折行
```

### 系統剪貼簿
```text
Ｌ-y - 複製到系統剪貼簿
Ｌ-d - 剪下到系統剪貼簿
Ｌ-p - 將系統剪貼簿的內容貼至游標之後
Ｌ-P - 將系統剪貼簿的內容貼至游標之前
```

### Plugins Hotkeys
```text
# NERDTree
F2     - 切換檔案目錄側邊欄

# NERD Commenter
L-cc   - 加上註解
L-cu   - 取消註解

# MiniBufExpl
L-be   - 切換顯示暫存區面板
L-bn   - 下一個暫存區
L-bp   - 上一個暫存區
L-q    - 關閉暫存區

# CtrlP
L-o    - 打開快速開啟檔案面板

# YouCompleteMe
Ｌ-\   - 展開程式碼

# UltiSnips
L-TAB  - 展開程式碼片段

# Ack
L-g    - 用 :Ack 查詢游標所在字串

# Dash
L-d    - 查詢 dash

# Auto Pair
M-w    - 自動將前面的空配對括弧套用到整個字串
M-j    - 跳至下一個配對括弧
M-b    - 當跳至下一個配對括弧是錯的時，回到跳躍點，並加入修正的配對括弧

# surround
S"     - 將選取的文字包上 ""
cs"'   - 將文字周圍的 " 改成 '
ds'    - 將文字周圍的 ' 刪除
dst    - 將文字周圍的 tag 刪除
```

### ~/.vimrc

* my [VIM configuration](https://gist.github.com/shouda/b7bf26b5fe0f91fc4658)