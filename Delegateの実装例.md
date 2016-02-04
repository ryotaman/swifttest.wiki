# Delegateメソッドのあるクラスの作成と利用


## 実装例

```
import UIKit
import Alamofire

// protocolの実装
@objc protocol SearchControllerDelegate{
    // API正常結果を返す
    func successSearch(result: NSDictionary)
    // API失敗
    optional func completeSearch(status: String)
    // API完了
    optional func failedSearch(error: NSError)
}

class SearchController{
    weak var delegate: SearchControllerDelegate?
    let API_URL = "http://api.gnavi.co.jp/RestSearchAPI/20150630/"

    let option: [String: AnyObject]?

    init(){
        option = ["format": "json", "keyid": Config.apikey]
    }

    // API Request 開始
    func start(){
        Alamofire.request(.GET, API_URL, parameters: option)
            .responseJSON { response in
                switch response.result{
                case .Success:
                    print("SUCCESS" )

                    self.delegate?.successSearch(response.result.value as! NSDictionary)
                    break
                case .Failure(let error):
                    print("ERROR")
                    print(response.result.value)
                     // optional型として設定し、呼び出し元で用意していない可能性がある場合は？を利用する
                    self.delegate?.failedSearch?(error)
                    break
                }
　　　　　　　　　 // optional型として設定し、呼び出し元で用意していない可能性がある場合は？を利用する
                self.delegate?.completeSearch?(response.result.description)
        }
    }

    func nextSearch(){
        Alamofire.request(.GET, API_URL, parameters: option)
            .responseJSON { response in
                debugPrint(response)
                self.delegate?.completeSearch!(response.result.description)
        }
    }
}

```

## 利用例

```
class ViewController: UIViewController,  SearchControllerDelegate {
let search = SearchController()

override func viewDidLoad() {
 super.viewDidLoad()
 
 search.delegate = self
 search.start()
}
// 実装が必須
func successSearch(result: NSDictionary){
  // resultに値が入って来る
}

// 実装は任意
func completeSearch(status: String){
}

}
func failedSearch(error: NSError){
}
```
