# FreeCAD get involved：https://github.com/FreeCAD/FreeCAD/
# 01：
1.  移除原先由 home_cadlab 資料夾另存的 .config (目的為發揮ungit路徑作用)。主要目的是不再以 Scrum -3 以及 Scrum -3@mde.tw 身分進行發送
* git config --unset --global user.name
* git config --unset --global user.email
2.  更改身分別為 40423217 以及 40423217@gm.nfu.edu.tw
* git config --global user.name "40423217"
* git config --global user.email "40423217@gm.nfu.edu.tw"
# 02：
* 不確定在Y:/cd project/cd cmstest/kungit 狀況下更新是否受 .config 中的 [proxy] 140.130.17.42:3128 影響，遂才出現 Received HTTP code 403 from proxy after CONNECT 錯誤警示
# 03：
1. 
* git clone 小組倉儲後並啟動 python wsgi.py 進入 https://loaclhost:9443，cmd 輸入 kungit 後 google chrome 彈出視窗輸入對應編輯 commit 名稱後行推送成功，並顯示推送身分為"40423217"。同時間遠端 github 並未出現所編輯完成推送之版本。
2. 測試 .gitconfig 檔案內 [name] 是否為對應 ungit 的編輯者身分
* git config --unset --global user.name "40423217"
* git config --global user.name "Scrum -00"
*  修改名稱後行編輯並重下 kungit 指令，後 google chrome 彈出視窗輸入對應編輯 commit 名稱推送成功，所示編輯者身分為"Scrum -00"，遂 .gitconfig 所對應之路徑問題，實為推送 ungit 所需之對應身分確認。
*  遂20190320