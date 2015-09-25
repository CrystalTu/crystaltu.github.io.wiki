## 安裝(Trouble Shooting)

請依照不同作業系統下載，先安裝R、再安裝RStudio
- [R Studio](https://www.rstudio.com/products/rstudio/download/)

Win 7 若是使用中文名稱作為主要使用者帳號，RStudio可能會無法正常運作，建議另設一英文帳號安裝。

## 如何安裝套件？

有兩種作法：

1. install.package(“套件名稱”)
2. 使用UI: Tools -> Install Packages….

*試試看：安裝 "deSolve" 套件

## 如何確定套件有安裝成功？

- 用library(“套件名稱”) 可以成功load進來使用函數
- 以installed.package(“套件名稱”) 查詢
- RStudio右下角Packages頁面中有列出套件名稱

## 為什麼套件安裝失敗？

- 請先確認網路連線狀況
- 檢查英文大小寫、全形半形
- 上CRAN確認目前R和RStudio安裝版本是否適用此套件
- 其他（os需要其他套件來執行程式）

## 如何使用套件？

library(“套件名稱”)

*部分套件在load時會顯示一些以紅字表示的提示訊息，有時是該套件中的函數覆蓋R的基本函數（如dplyr中也有filter），有時是其他訊息（如開發社群mailing list），但這些都不一定是error，請放心使用。