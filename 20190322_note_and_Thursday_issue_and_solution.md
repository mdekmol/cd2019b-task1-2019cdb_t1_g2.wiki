# FreeCAD get involved：https://github.com/FreeCAD/FreeCAD/
# 01：
1. * 移除原先由 home_cadlab 資料夾另存的 .config (目的為發揮ungit路徑作用)。主要目的是不再以 Scrum -3 以及 Scrum -3@mde.tw 身分進行發送
* git config --unset --global user.name
* git config --unset --global user.email
2. * 更改身分別為 40423217 以及 40423217@gm.nfu.edu.tw
* git config --global user.name "40423217"
* git config --global user.email "40423217@gm.nfu.edu.tw"
# 02：
* 不確定在Y:/cd project/cd cmstest/kungit 狀況下更新是否受 .config 中的 [proxy] 140.130.17.42:3128 影響，遂才出現 Received HTTP code 403 from proxy after CONNECT 錯誤警示