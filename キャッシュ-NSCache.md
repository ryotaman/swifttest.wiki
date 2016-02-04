# キャッシュの使い方

NSCacheが用意されています。

使い方はDictionary型と似ています。

## キャッシュを利用する

APIの結果データや、画像のデータなど、URLをキーとしてデータをキャッシュすることも出来ます。

```
// 用途別に分けると良い
let imageCache: NSCache = NSCache()
let apiCache: NSCache = NSCache()

imageCache.countLimit = 100 // 100件まで保存可能にする　それ以上は先に保存したものを破棄

let imageURL: String = "http://hogehoge.com/test.jpg"
let imageData: UIImage = UIImage(data: "imageURLから取得した画像データ")
//保存法
imageCache.setObject( imageData , imageURL )

// 取得法
let cacheData = imageCache.objectForKey( imageURL ) // imageData が取得出来るが型がわからない
let cacheData: UIImage = (imageCache.objectForKey(imageURL) as! UIImage) // 型を指定してあげる
```

### 実際にキャッシュを利用する場合

存在チェックをして利用する

```
let imageView: UIImageView = UIImageView(frame: ** )

if( imageCache.objectForKey( imageURL ) == nil){
  //  imageURLから画像を取得してくる処理
  imageData = ***
  imageView.image = imageData
  imageCache.setObject( imageData , imageURL ) // キャッシュさせる
}else{
  imageView.image = (imageCache.objectForKey(imageURL) as! UIImage) // 型を指定してあげる

}
```