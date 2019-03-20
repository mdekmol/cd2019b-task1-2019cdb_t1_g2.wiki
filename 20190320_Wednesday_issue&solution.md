01：# 
1. clone 位址：https://github.com/mdecourse/cmstest.git
2. (cmd視窗執行)Y:/cd project/cd cmstest/python wsgi.py 進入將 cmstest clone 的檔案位址
3. https://localhost：9443 進入測試網站
4. 進行改版( save → generate_page )
* Q：同步推送的位址會在哪裡？
* Q：怎麼曉得更新的位址在哪？

02：# 

### .config (由 SciTE 開啟後內容)
###   [user]
### 	name = scrum-3
### 	email = scrum3@mde.tw
###   [http]
### 	proxy = http://140.130.17.42:3128
* Q：user 所示的 name 和 email 位址代表是什麼意思？

03：# 
1. (cmd視窗執行)Y:/cd project/cd cmstest/kungit
2. Google chrome 彈出視窗出現 error 訊息：
     fatal: unable to access 'https://github.com/mdecourse/cmstest/': Received HTTP code 403 from proxy after CONNECT

* 進入Google chrome ungit 彈出視窗，Erroe 警告內文仍可檢視先前版本編輯，發現先前版本新增者為 Scrum，並且編輯紀錄為 5 days ago(且為上週課堂操作示範改版內容)。
* Q：言下之意我判斷之前在此所更新的該 cmstest 和示範教材為同一個版本序列，遂若我端逕自更新成立會覆蓋教材，且連同 https://github.com/mdecourse/cmstest.git 位址也將被覆蓋？

04：# 
* clone 小組倉儲時同樣遇到童狀況三(上述)
* Y:\project>git clone https://github.com/mdekmol/cd2019b-task1-2019cdb_t1_g2.wiki.git
* Cloning into 'cd2019b-task1-2019cdb_t1_g2.wiki'...
fatal: unable to access 'https://github.com/mdekmol/cd2019b-task1-2019cdb_t1_g2.wiki.git/': Received HTTP code 403 from proxy after CONNECT