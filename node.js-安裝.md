# Node.js 安裝

這裡會展示 `Linux` 系統上從原始碼包做編譯的過程，步驟有：
* 下載/clone 原始碼資源
* 解壓縮後做編譯動作
* 檢查
* 安裝進系統

## 下載/clone

* 到下載[位置](https://nodejs.org/en/download/current/)後，選擇 `Source Code` 的選項做下載

## 解壓縮後做編譯動作
* 解壓縮該下載的壓縮包，進到資料夾中
* 檢查你的環境是否符合這裡的[要求](https://github.com/nodejs/node/blob/master/BUILDING.md#unix--macos)
* 確認相依性無誤後，可以開始做配置及編譯:

### configure 
```bash
# config
$ ./configure
```
* 若有問題會再這裡報錯，表示你的環境還缺少編譯的需求

### make 
* 如果 configure 那步沒有問題，則可以開始做編譯
```bash
$ make -j4
```
* 這一步會花上幾十分中的時間（取決於你的電腦好壞 ^^ 會有所誤差）

### 編譯完成後
* 編譯完成後，可以做測試，確認編譯後的產生的執行檔是否可以使用（也需要一點時間）
```
$ make test
```
* 若正確無誤、或是想跳過上面 `make test`，還可做簡單的測試
```
$ ./node -e "console.log('Hello from Node.js ' + process.version)"
```
* 如果要正確印出內容，則基本上表示沒有問題

## 安裝
* 做了以上的動作如果都正常，就可以準備安裝進系統當中了，運行以下指令即可完成！
```
$ sudo make install 
```

## Reference
* [安裝參考](https://github.com/nodejs/node/blob/master/BUILDING.md)