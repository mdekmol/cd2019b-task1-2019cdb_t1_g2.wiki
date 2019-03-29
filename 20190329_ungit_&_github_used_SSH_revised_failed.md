## * 小組人員協同狀況描述
原始倉儲資料在進行小組協同時，A 組員持續執行 github 遠端更新，B 組員僅利用原始版本在近端編輯並在 ungit 持續 commit；在原始倉儲多次版本更新後，B 組員利用 SSH 推送出現錯誤，無法更新。

## * .ssh/home/config 檔案內容
- ProxyCommand y:/PortableGit/mingw64/bin/connect.exe -H proxy.kmol.info:3128 %h %p
-  
- # for user1
- # url = git@github.com_user1:user1/cmstest.git
- Host github.com_user1
-     User git
-     Port 22
-     Hostname github.com
-  
-     IdentityFile "y:\home\.ssh\id_rsa_user1"
-  
-     TCPKeepAlive yes
-     IdentitiesOnly yes
-      
- # for user2
- # url = git@github.com_user2:user2/user2.com.git
- Host github.com_user2
-     Port 22
-     Hostname github.com
-  
-     IdentityFile "y:\home\.ssh\id_rsa_user2"
-  
-     TCPKeepAlive yes
-     IdentitiesOnly yes