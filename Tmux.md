# tmux

### 切換面板
```text
* C-a + o     順時針切換面板
* C-a + O     逆時針交換面板
* C-a + UP    切換至上方面版
* C-a + DOWN  切換至下方面版
* C-a + LEFT  切換至左方面版
* C-a + RIGHT 切換至右方面版
```

### 複製貼上（vi 模式）
``` text
* C-a + ESC 進入複製模式（vi 模式）
* 0 移至行首，$ 移至行尾
* H 移至螢幕頂端，M 移至螢幕中間，L 移至螢幕下端
* : 移至行號
* b 前一詞組，w 下一詞組
* C-b 上一頁，C-f 下一頁，C-u 上半頁，C-d 下半頁
* ? 向前搜尋，/ 向後搜尋，n 再次搜尋
* v 選擇文字，ESC 取消選擇範圍，y 複製
* q 離開複製模式
* C-a + p 貼到 tmux
* C-a + y 貼到系統剪貼簿（可用 command + v 貼至其他地方）
```

### config
* [终端环境之tmux](http://foocoder.com/blog/zhong-duan-huan-jing-zhi-tmux.html/)
* [使用Teamocil来组织开发环境](http://imtx.me/archives/1805.html)
* [コマンド1つでRails開発用tmuxパネルを構築する](http://qiita.com/yaotti/items/f9d36f142fc232fdbdf2)

### ~/.tmux.conf

* my [tmux configuration](https://gist.github.com/shouda/96d19fee1c46df7cc7c8)

### ~/.tmux/default.conf

```apache
# default layout
select-pane -t 1 # select the first (1) pane
split-window -h -p 40 # split it into two halves
select-pane -t 2 # select the new, second (2) pane
split-window -v -p 30 # split it into two halves
select-pane -t 1
```