# Известные фичи:

1. Если используются FESection с кастомными view, к которым нужно получать доступ, при выполнении refresh() нужно самостоятельно следить, чтобы эти view не пересоздавались. Можно сохранить ее в свойстве контроллера, инициализировать во время первого вызова getSections() и затем использовать при последующих вызовах этот экземпляр:


```swift
var customView: UIView?

func getSections() -> [FESection] {
    if customView == nil {
        customView = UIView()
    }

    let section = FESection(view: customView!, height: 40)
    return [section]
}
```
