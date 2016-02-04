# TableViewのセパレータを操作する

## セパレータを横幅いっぱいにしたい場合


```

cell.separatorInset = UIEdgeInsetsZero
cell.layoutMargins = UIEdgeInsetsZero
// 上記２つを設定してもまだ余白が出来る場合は下記をfalseと設定してみる。
if cell.respondsToSelector("preservesSuperviewLayoutMargins") {
    cell.preservesSuperviewLayoutMargins = false
}
```