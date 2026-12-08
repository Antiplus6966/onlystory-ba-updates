# onlystory-ba-updates

Onlystory 桌面版的下載清單更新。這個 repo 只放發佈用的檔案，不含程式碼。

每一版清單是一個 Release，附兩個檔案：

- `version.json`：清單的 `serial`、名稱、發佈日期、需要的最低 App 版本，以及清單包的大小與 SHA-256。
- `ba-list-<serial>.pack`：清單包（gzip），內含章節目錄、下載 recipe 與釘選的原始檔清單。

App 在設定頁按下檢查更新時，讀取 `releases/latest/download/version.json`；`serial` 比使用中的清單大，才會下載清單包，並驗證全部雜湊後才套用。清單只記錄官方檔案的網址與雜湊，素材本身由 App 從官方來源下載，不放在這裡。
