# LuaHTIP の使い方について

* Windows
  * WireSharkの Help -> About WireShark　に　Luaのサポートを確認する
  * 同じAbout WireSharkの「Folders」に「Global configuration」のパスに入り、ファイル「init.lua」をオープンする
  * お好きなところにLuaHTIPの「.lua」ファイルをダウンロードし、パスをメモする
  *「init.lua」ファイルの最後に「dofile("「ファイルのパス」")」を加え、セーブする(管理者権限が必要かもしれない)
  * プラグイン完成

* Linux
  * LinuxOSにあるTerminalを起動し、次のように実装する。
  * Wiresharkのインストール
    * 次のコマンドを入力してください。  
      `sudo apt install wireshark`  
      (ubuntu初めてインストールした方は必要なら、`sudo apt update`、`sudo apt upgrade`、`sudo apt install gcc g++`というコマンドを入力してください）
  * LuaHTIPを認識させる「htip_dissector.lua」ファイルの用意
    * Terminalで次のコマンドを入力してください。  
    `git clone http://tangit.jaist.ac.jp/git/luahtip.git`  
    (一般的にダウンロードしたhtip_dissector.luaファイルはDownloadsファイルで保存)  
    * Terminalで「htip_dissector.lua」ファイルの保存場所に入り、次のコマンドを入力してください。
    `chmod 777 htip_dissector.lua`  
   「htip_dissector.lua」ファイルの権限を最高レベルで設定する。
  * Wiresharkに「htip_dissector.lua」ファイルのプラグイン
    * Terminalで次のコマンドを入力してください。  
    `sudo wireshark`  
    注意:WireShark一回目起動するときに、notsuperuserがパケットをキャプチャできるかという問題をyesって回答してください。  
    WireSharkを起動し、Help -> About WireShark のところでLuaのサポートを確認する。
    * 同じAbout WireSharkの「Folders」に「Global configuration」のパスに入り、２でダウンロードした「htip_dissector.lua」ファイルを開いたファイルに複製する。
    * ファイル「init.lua」をオープンし、最後に「dofile(DATA_DIR.." htip_dissector.lua")」を書き添え、右上の「save」でセーブする。
  * プラグイン成功するかどうか確認
    * Terminalで次のコマンドを入力してください。  
    `sudo dpkg-reconfigure wireshark-common`  
    回答:yes。Notsuperuserはパケットをキャプチャできるようにするので。
    * Terminalで次のコマンドを入力してください。  
    `wireshark`  
    WireSharkを起動し、一番目のインタフェースを選び、開いたウィンドウでHTIPというプロトコル使ったパケットが届けることが確認できる。  
    起動する際に不正が発生すると、TerminalやOSを再起動する必要があるかもしれない。  
    もし何かあったら、次のリンクに普通のユーザでもパケットをキャプチャできるようにするコマンドを参考してください（コマンドをすべて打つ）。  
    https://wiki.wireshark.org/CaptureSetup/CapturePrivileges  
    注意:Notsuperuserではないと、HTIPで使ったパケットが届けることが確認できない。
  * wireshareでeth0,wlanなどを見えないなら"sudo setcap 'CAP_NET_RAW+eip CAP_NET_ADMIN+eip' /usr/bin/dumpcap" コマンドを実行し、再起動後"wireshark"コマンドでwiresharkを起動する
    * 注意：“sudo wireshark”コマンドでwiresharkを起動すると、luaプラグインが使われない

* Mac
  1. Wireshark⇨About Wireshark⇨Luaスクリプト機能が利用可能かどうかを確かめる。(“with Lua”があれば、Luaスクリプトが対応できる)
  2. init.luaを開き、Luaスクリプトのサポートについて設定する。  
    パス:(C:\Program Files\Wireshark\init.lua)あるいは(Wireshark⇨About Wireshark⇨Lua Folders⇨Global configuration)  
    ```
    ---------------------------------------------------------------  
    ---------------------------------------------------------------  
    -- Set disable_lua to true to disable Lua support.  
    disable_lua = false  
    
    if disable_lua then  
      return  
    end  
    ---------------------------------------------------------------  
    ---------------------------------------------------------------  
    ```
  3. init.luaファイルの最後の部分にdofile(“htip_dissector.lua”)を追加する。
  4. Wiresharkの起動時に“htip_dissector.lua”を読み込んで、htipプロトコルを解析することが可能となる。


